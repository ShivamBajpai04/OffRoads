# OffRoads — Sensor & Measurement Reference (iPhone 13)

Reference for the whiteboard design of the offline trek tracker. Covers every measurement used: what it physically senses, what it gives you, and how.

> **Corrections to earlier notes**
> - **iOS apps can't read the ambient light sensor.** There's no public API for it. It's not part of the design.
> - **The proximity sensor is only readable while your app is open on screen.** For deciding "pocket or hand", use **screen locked or app in background** as the main signal.
> - **`CMPedometer` has no timestamps for individual steps.** Per-step integration needs our own step detector (E4).

---

## Part 1: Raw measurements

### 1. Accelerometer
| | |
|---|---|
| **Measures** | Specific force along the phone's x, y, z axes: gravity **plus** any acceleration of the phone. At rest it reads 1 g pointing vertically. |
| **Physics** | A tiny silicon mass (MEMS) on springs. Acceleration moves it, and the change in capacitance gives the displacement. |
| **Units / rate** | g (1 g = 9.81 m/s²), up to about 100 Hz |
| **API** | `CMMotionManager` → `CMDeviceMotion.gravity` + `.userAcceleration` (already separated) |
| **Gives you** | ① Which way is **down** (gravity) ② **Step timing** ③ Step-length features (bounce, intensity) ④ Forward-back sway |
| **How** | Low-pass filter → gravity → "down". The rest is body motion: rotate it into north/east/up coordinates, take the vertical part, and each peak is one step. |
| **Errors** | Noise and a small bias. Integrating it twice drifts with t², so **never integrate it for longer than one step.** |

### 2. Gyroscope
| | |
|---|---|
| **Measures** | Rotation rate around the phone's x, y, z axes |
| **Physics** | A vibrating MEMS mass. Rotation creates a Coriolis force proportional to the rotation rate. |
| **Units / rate** | rad/s, up to about 100 Hz |
| **API** | `CMDeviceMotion.rotationRate` (bias already removed) |
| **Gives you** | ① Smooth **short-term orientation change** ② **Leg-swing axis**, which gives walking direction in a pocket ③ Detection of phone shifts and pick-ups |
| **How** | Integrate rate × dt to get the angle change. PCA on the rotation rate in north/east/up coordinates gives the hip hinge axis. |
| **Errors** | Bias drift of a few °/min if left uncorrected. That's why it's fused with the magnetometer. |

### 3. Magnetometer
| | |
|---|---|
| **Measures** | Magnetic field vector along the phone's x, y, z axes (Earth's field is about 25–65 µT and dips steeply into the ground) |
| **Physics** | Hall-effect or magnetoresistive sensor: the field changes the voltage or resistance of the sensing element. |
| **Units / rate** | µT, up to about 100 Hz |
| **API** | `CMDeviceMotion.magneticField` (calibrated) + `.accuracy` |
| **Gives you** | **Absolute heading reference** (magnetic north), so heading can't drift over time |
| **How** | Combine with gravity in a tilt-compensated compass (E1). |
| **Errors** | Iron-rich rock, metal gear and magnetic cases. The phone's own components cause a fixed offset ("hard iron") and a shape distortion ("soft iron"); iOS calibrates both. |

### 4. Barometer
| | |
|---|---|
| **Measures** | Absolute air pressure |
| **Physics** | A MEMS membrane over a sealed cavity. Pressure bends it, and the bending is measured electrically. |
| **Units / rate** | kPa, about 1 Hz |
| **API** | `CMAltimeter`: `startRelativeAltitudeUpdates` (Δaltitude + pressure), `startAbsoluteAltitudeUpdates` (iOS 15+) |
| **Gives you** | ① **Altitude change** Δh ② Slope ③ Absolute altitude for matching against terrain data |
| **How** | Pressure drops about 12 Pa per metre climbed (≈ 8.3 m per hPa). Use the hypsometric equation (E7). |
| **Errors** | Very precise over minutes once filtered (around 10 cm). Weather drift over hours (1 hPa ≈ 8 m). Squeezing the phone, body heat and wind cause spikes (see Addendum B). |

### 5. GNSS receiver (GPS, GLONASS, Galileo, BeiDou, QZSS)
| | |
|---|---|
| **Measures** | How long signals take to arrive from satellites, and their Doppler shift |
| **Physics** | Each satellite broadcasts its own time and position. With 4 or more satellites you solve for x, y, z and the phone's clock error. The Doppler shift gives velocity. |
| **Units / rate** | Latitude/longitude/altitude, horizontal accuracy (m), speed (m/s), course (°), about 1 Hz |
| **API** | `CLLocationManager` → `CLLocation` |
| **Gives you** | **Absolute position fixes**: resets drift and calibrates step length and barometer altitude |
| **How** | Use a fix only if `horizontalAccuracy` is below a threshold (e.g. 20 m). |
| **Errors** | Slow first fix without data, bounces off cliffs, blocked in gorges. **Works in airplane mode.** |

### 6. Proximity sensor (secondary)
| | |
|---|---|
| **Measures** | Whether something is within a few cm of the front of the phone (infrared reflection) |
| **API** | `UIDevice.isProximityMonitoringEnabled` / `.proximityState`. **App open on screen only.** |
| **Gives you** | A hint for "in pocket or held to a surface" while the app is open |

---

## Part 2: Values iOS works out for you (computed from the raw sensors)

| Output | Computed from | Gives you | Watch out |
|---|---|---|---|
| **`CMDeviceMotion.attitude`** | Accelerometer + gyroscope + magnetometer, fused by Apple | Full phone orientation relative to **magnetic north + vertical** (`.xMagneticNorthZVertical`), as a quaternion or rotation matrix | Check the rotation matrix convention with a test: point the phone at a known bearing |
| **`CMPedometer`** | Accelerometer, on the motion coprocessor | Step **counts**, distance, cadence, pace, floors climbed, **in batches every few seconds** | ⚠️ No timestamps for individual steps. Use our own step detector; `CMPedometer` is a cross-check. |
| **`CMMotionActivityManager`** | Accelerometer | Walking / running / stationary, with a confidence level | A few seconds of delay. Fine for deciding stationary vs walking. |
| **App/screen state** | iOS | Locked or in background → phone isn't being read (pocket mode) | The most reliable carry-mode signal |

---

## Part 3: Reference data you bring along (not measurements)

| Data | Gives you |
|---|---|
| **World Magnetic Model** coefficients (a few KB) | Magnetic declination at your latitude/longitude, to convert magnetic to true heading |
| **Elevation model** (Copernicus GLO-30 / SRTM) | Ground elevation at any point, to check against barometric altitude |
| **Trail network** (OpenStreetMap) | Where you're physically able to be |
| **Known points** (summits, passes, huts, junctions) | Exact positions and elevations for resets |
| **Your calibration constants** | Step-length coefficients, leg length |

---

## Part 4: Equation sheet

**Coordinates:** phone frame (x, y, z on the device) → world frame (North, East, Up). `R` = rotation matrix from attitude.

**E1. Tilt-compensated heading**
```
D = normalize(gravity)      E = normalize(D × M)      N = E × D
ψ_mag = atan2(f·E, f·N)            f = chosen phone axis
```

**E2. Fusion (complementary filter; Apple does a 3D version of this)**
```
ψ = α·(ψ + ω_z,world·dt) + (1−α)·ψ_mag        α ≈ 0.98 @ 50 Hz
```

**E3. Convert to world frame**
```
a_world = R · userAcceleration        ω_world = R · rotationRate
```

**E4. Step detection (our own)**
```
step at peak of lowpass(a_up)  where  a_up > threshold  and  Δt since last step > 0.3 s
```

**E5. Step length** (fit to your own data)
```
Frequency:   L = a·f_step + b
Weinberg:    L = K·(a_up,max − a_up,min)^¼
Pendulum:    L = 2·√(2·l·h − h²)     h = ∬ a_up over ONE step, then reset
Combined:    L = c₀ + c₁·f + c₂·σ(a) + c₃·slope
```

**E6. Walking direction (pocket)**
```
Leg swing:  C = cov(ω_world,horizontal) over 2–3 strides → main axis k
            forward = Up × k                    (a line; pick the sign by continuity)
Sway:       main axis of cov(a_world,horizontal)        (cross-check)
Hand mode:  heading of phone +Y axis via E1/attitude
True:       ψ_true = ψ_walk + declination(lat, lon)
```

**E7. Altitude**
```
h = 44330 · (1 − (P / P₀)^(1/5.255))        Δh ≈ −8.3 m per +1 hPa
```

**E8. Position update (per step k)**
```
ψ̄ₖ = atan2(Σ sin ψ, Σ cos ψ) over the step       (circular mean)
dₖ  = √(Lₖ² − Δhₖ²)                               (Δhₖ from FILTERED altitude, see Addendum B)
lat += dₖ·cos ψ̄ₖ / R_earth
lon += dₖ·sin ψ̄ₖ / (R_earth · cos lat)
v   = dₖ / Δtₖ
```

**E9. Particle filter weights**
```
w ∝ exp(−(h_baro − h_DEM(x))² / 2σ_h²)  ×  trail_likelihood(x)  ×  GPS_likelihood(x)   [when available]
```

**E10. Online step-length calibration**
```
over a segment with known distance D and N steps → recursive least squares (RLS) update of c₀…c₃ so that Σ Lₖ ≈ D
```

**E11. Barometer + vertical acceleration fusion (see Addendum B)**
```
h = β·(h + v_up·dt + ½·a_up·dt²) + (1−β)·h_baro        v_up corrected by the same filter
```

---

## Part 5: The whole pipeline

```
ACCEL ─┐
GYRO  ─┼─► CMDeviceMotion ─► attitude R ─┬─► world-frame a, ω
MAG   ─┘                                 │
                                         ├─► Step detector (E4) ──► step times
                                         ├─► Step length (E5) ────► Lₖ
                                         └─► Walking dir (E6) ────► ψₖ  ◄── carry mode
BARO ──► CMAltimeter ─► filter (E7/E11) ────► Δhₖ, h                    (screen state,
                                                                          activity,
          Lₖ, ψₖ, Δhₖ ──► Position update (E8) ──► Particle filter (E9)   proximity)
                                                        ▲   │
         DEM + Trails + Known points + GPS fixes ───────┘   ├─► position ± uncertainty
                                                            └─► calibration (E10)
```

### One iOS behaviour to plan for
iOS suspends apps in the background, which stops Core Motion updates. The usual way to keep a tracker running with the screen locked is to keep a **location session active** (background location mode), even at low accuracy. That fits the plan to check GPS occasionally anyway, but it counts against the battery budget.

---

## Addendum A: "Internal" vs "non-internal" sensors in sensor apps

All of these sensors are physically inside the phone. The split is the **app's own grouping**, most likely by which iOS framework and permission each reading comes from:

| App's group | Likely source | Permission |
|---|---|---|
| Accelerometer, gravity, gyro, orientation | Core Motion device-motion stream (one fused, high-rate stream) | None |
| Barometer | `CMAltimeter` | Motion & Fitness |
| Compass, location | Core Location | Location |
| Magnetometer | Core Motion or Core Location, depending on the app | Varies |

Note: **gravity and orientation aren't sensors.** They're sensor-fusion outputs (`CMDeviceMotion.gravity` and `.attitude`). If the app's orientation yaw doesn't match the compass, it's using `.xArbitraryZVertical` (no magnetometer, so yaw isn't tied to north and drifts). Our app must use `.xMagneticNorthZVertical`.

## Addendum B: Why the barometer looks so noisy, and how to handle it

**Sources of variance**
- **Height sensitivity:** 1 m ≈ 12 Pa. Moving the phone from table to face is already 0.3–0.5 m of "altitude".
- **Squeezing the phone:** the iPhone 13 is water-sealed (IP68). Pressing the screen or flexing the body changes the air pressure inside the case, and the barometer sees spikes. **In a trouser pocket your thigh squeezes the phone every step.**
- **Temperature:** hand or body heat changes the pressure inside the case and the sensor's own reading.
- **Wind / airflow / doors / AC:** real pressure changes of several Pa.
- **Absolute altitude** (`CMAbsoluteAltitudeData`) is blended with GPS, so it can jump when a GPS fix arrives.
- Sensor noise itself: about ±1–3 Pa per sample (±0.1–0.25 m).

**Consequence for the design**
- On a 20% grade with a 0.7 m step, the real Δh per step is about 0.14 m, the **same size as the noise**. Differencing raw barometer readings step by step gives garbage.
- The slope geometry correction `√(L² − Δh²)` is small anyway (about 2% at a 20% grade). Slope matters mainly through the step-length model (E5, c₃·slope term).

**Handling**
1. **Measure slope over longer windows** (10–30 s or 20–40 steps): fit a line to altitude vs time, and use its slope for every step in the window.
2. **Fuse with vertical acceleration** (E11), the same trick as heading: accelerometer for short-term changes, barometer for the long-term trend.
3. **Reject outliers / median filter** to remove squeeze spikes (look for spikes that line up with step impacts).
4. **For terrain matching (E9) use σ_h of several metres**, not centimetres.
5. **Reset weather drift** at known elevations and on good GPS fixes.

**Observed on the table (untouched):** about ±0.1 m of jitter. This is normal: 0.1 m ≈ 1.2 Pa, which is the sensor's noise floor plus real indoor pressure ripple (HVAC, doors, wind on the building). It's far finer than the design needs: elevation model error is 2–5 m, weather drift is metres per hour, and averaging N samples cuts noise by √N (10 s at 1 Hz → ~3 cm). Worry only if a still phone shows swings of 0.5 m or more on relative altitude.

**Quick test:** log the barometer with the phone flat on a table, untouched, for 2 minutes. Then hold it, then walk with it in your pocket. Comparing the three shows how much is sensor noise and how much comes from handling and squeezing.
