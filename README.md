# Solar PV Array with 5 kHz Boost Converter and P&O MPPT (Simulink)

Discrete-time Simulink simulation (`PVArray.slx`) of a **4.26 kW** solar photovoltaic (PV) array feeding a **5 kHz** DC-DC boost converter and a stepped resistive load (`R_load`), regulated by a Perturb & Observe (P&O) Maximum Power Point Tracking (MPPT) MATLAB Function (`fduty`).

## System Overview
- **Source & Sensing:** User-defined PV array (`2` parallel strings of `10` series modules) driven by stepped irradiance (`1000`, `800`, `500 W/m^2`) at `25 °C`, with `V_PV` and `I_PV` extracted via a Bus Selector to compute instantaneous PV power.
- **Power Stage:** Input RC filter (`200 µF`, `1 mΩ`), series RL boost branch (`560 µH`, `1 mΩ`), boost switch/diode stage driven by a `5 kHz` PWM generator (`D_gate`), output RC filter (`4700 µF`, `1 mΩ`), and a variable resistive load (`R_load`) stepped across `40 Ω`, `50 Ω`, and `250 Ω`.
- **MPPT Controller (`fduty`):** Compares current and one-sample-delayed `Vpv` and `Ppv` (`1/z` unit delays set to `1e-3` s) to adjust duty cycle `D` by `dD = 0.001`, clamped between `Dmin = 0.1` and `Dmax = 0.95`.

![Simulink Block Diagram](simulink-model.png)

## Key Parameters
| Parameter | Value | Notes |
| :--- | :--- | :--- |
| PV Array Rating | `290 V`, `14.7 A` (`4263 W`) | `2` parallel × `10` series (`213.15 W` module at STC) |
| Solver (`powergui`) | Discrete, `50 µs` (`20 kHz`) | Stop time: `10.0 s` |
| PWM Frequency | `5000 Hz` (`5 kHz`) | `200 µs` switching period |
| MPPT Delay (`1/z`) | `1e-3` s (`1 kHz`) | Set on the three `1/z` unit delay blocks |
| Inductor / Capacitors | `L = 560 µH`, `Cin = 200 µF`, `Cout = 4700 µF` | Each branch includes `1 mΩ` series resistance |
| Load (`R_load`) | `[40, 40, 50, 50, 250, 250] Ω` | Stepped at `[0, 1, 2, 3, 4, 5]` s |

## Simulation Observations
- **Baseline (`1e-3` s MPPT delay):** Tracks irradiance steps cleanly (~4250 W at `1000 W/m^2`, ~3450 W at `800 W/m^2`, and ~2167 W at `500 W/m^2`), with a repeating oscillation appearing around `t = 5 s` alongside the `250 Ω` load step.
- **Fixed `50 Ω` Load Test:** Removing the `250 Ω` load jump eliminated the `t = 5 s` oscillation, while duty cycle `D` chattered near `0.25` at `1000 W/m^2` and hit `Dmin = 0.1` at lower irradiance.
- **Step Size Test (`dD = 0.005` vs. `0.001`):** A larger step widened duty-cycle oscillation and caused deeper downward power dips near peak power.

![PV Power and Irradiance](power-irradiance.png)
![Duty Cycle Response](duty-cycle.png)

## How to Run
1. Open `PVArray.slx` in MATLAB and Simulink (requires Simscape Electrical).
2. Verify the `powergui` block is set to **Discrete** with a sample time of `50e-6` s.
3. Click **Run** (`10.0 s` stop time) and inspect the Scope blocks for PV power, irradiance, duty cycle, and load voltage.
