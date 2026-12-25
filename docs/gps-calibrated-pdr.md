# GPS-calibrated PDR + adaptive EKF

Notebook: `pdr_gps.ipynb`. Status: code written and smoke-tested on synthetic GPS; waiting on a real outdoor walk/run recording.

## Idea

GPS is the teacher. While GPS is available (trek start, open ridges), use it to learn the two things step-based dead reckoning gets wrong: **how long my steps are** and **which way the phone points relative to where I'm walking**. When GPS drops out, keep walking on the learned values.

## Pipeline

1. **GPS → local metres.** Flat-earth E/N around the first good fix. Drop fixes with `horizontalAccuracy > 15 m`, `speedAccuracy > 0.5 m/s` or invalid (−1) values.
2. **Steps.** Peaks of smoothed world-vertical acceleration; windows are in seconds (0.15 s smoothing, 0.3 s min spacing) so any sample rate and running cadence (~3 Hz) work.
3. **Per-step features.** Cadence f = 1/Δt, Weinberg W = (a_max − a_min)^¼, GPS step length L = v_Doppler · Δt.
4. **5 s windows.** L = Doppler distance / steps. Cross-check on straight windows: chord between GPS positions ÷ Doppler distance ≈ 1.
5. **Step-length model.** L = c₀ + c₁·f + c₂·W, fit on the first half, tested on the second half (vs a constant step length). Slope terms (uphill/downhill) are left out: flat roads can't teach them.
6. **Heading offset.** Pick the phone axis that is most horizontal in the pocket; offset b = GPS course − that axis's magnetic bearing. b absorbs both pocket orientation and magnetic declination.
7. **Free run.** One GPS fix at the start, then steps + heading only, to see raw drift.

## Adaptive EKF

State **x = [E, N, b, s]**: position, heading offset, step-length scale.

- **Predict** (each step k, β = θₖ + b): E += s·Lₖ·sin β, N += s·Lₖ·cos β; b and s random-walk.
  Process noise from step-length error σ_L (model test RMS) and heading noise σ_θ (3°/step).
- **Update** (each GPS fix): z = [E, N], R = (horizontalAccuracy / 1.5)² · I. iOS accuracy is a ~68 % radius ≈ 1.5σ, and it changes per fix, so R adapts on its own.
- **Gating:** reject a fix if NIS = νᵀS⁻¹ν > 9.21 (χ², 2 dof, 99 %), unless 5 in a row were rejected (recovery after divergence).
- **Adaptive Q:** λ = clip(mean NIS of last 10 fixes / 2, 1, 20) scales process noise; NIS should average 2 if Q is right.

## Tests in the notebook

- **Outage:** hide the middle third of GPS, measure max error during the gap.
- **Duty cycle:** use one fix every 1 … 600 s and report RMS / max error against all good fixes. This feeds the battery question (how rarely can GPS be switched on?).

## Known limits

- Fixes are applied at the nearest step time (≤ ~0.5 s offset, < 1 m at walking speed).
- σ_θ, the b and s random walks, and the step detector threshold were tuned on hand-held indoor data; they need re-tuning on pocket data.
- Warm-start delay of real GPS duty cycling isn't simulated.

## Recording protocol (Sensor Logger)

Phone in pocket, 50–100 Hz, Location on, Low Power Mode off. 30 s standing still under open sky at the start, walk and run, straights and turns, end where you started.
