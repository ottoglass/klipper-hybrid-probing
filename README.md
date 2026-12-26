# Dual-Probe Klipper Macros (Load-Cell + Eddy)

Automated X-axis twist compensation for Klipper using a load-cell Z-endstop datum paired with an eddy-current `PROBE` sweep.

## Versions

* **v1 (Current — Single-Y tested):** Tested on Klipper up to `v0.14.0-0` on a single Y sweep (`y: 125`). Uses explicit macro offset variables (`probe_x_offset`, `probe_y_offset`) to position the eddy coil at target `(x, y)` coordinates.

## Requirements

* **Firmware:** Klipper (tested up to `v0.14.0-0`).
* **Homing / Datum:** Load-cell configured as the Z endstop, with `G28 Z` restricted to Z-only motion (no XY moves during Z homing), e.g.:

  ```jinja2
  {% if 'Z' in params %}
      SET_PIN PIN=_probe_ready VALUE=1
      G28 Z
      SET_PIN PIN=_probe_ready VALUE=0
      G0 Z3
  {% endif %}
  ```
* **Probing stack:** Eddy-current probe supporting `PROBE SAMPLES=...` and `printer.probe.last_z_result`.
* **Config features:** `[axis_twist_compensation]`, `[delayed_gcode]`, and `[save_variables]` (for v2 multi-Y persistence).
* **Operator baseline:** Familiarity with Klipper macro state machines, `SAVE_CONFIG` / `FIRMWARE_RESTART` workflows, and coordinate/offset verification.

## Setup

1. **Install the macro:** Add the macro and its runner/tick helpers (no inline `.cfg` bundle; keep your macro definitions in your existing include tree).
2. **Configure macro variables:** Match the sweep geometry, offsets, feedrates, and runtime buffers to your kinematics:
   * `points`: `7`
   * `y`: `125`
   * `x_start`: `10`
   * `x_end`: `225`
   * `z_hop`: `3`
   * `probe_x_offset`: `0.0` (nozzle minus eddy coil)
   * `probe_y_offset`: `16.9` (nozzle minus eddy coil)
   * `xy_feed`: `6000` (mm/min)
   * `z_feed`: `1500` (mm/min)
   * `step_index`: `0` (runtime buffer, reset per run)
   * `eddy_samples`: `[]` (runtime buffer, reset per run)
3. **Thermal state:** Follow standard Klipper calibration guidance for bed/chamber temperature.
4. **Run the sweep:** Execute `CALIBRATE_TWIST_EDDY` and let the `delayed_gcode` loop complete all `points` samples.
5. **Apply & restart:** Transfer the resulting `[axis_twist_compensation]` values (`compensation_start_x`, `compensation_end_x`, `z_compensations`) and run `FIRMWARE_RESTART`.

## Verification

* Run a post-apply sweep and verify if it flattens
* Confirm `compensation_start_x` and `compensation_end_x` match `x_start` and `x_end`.
