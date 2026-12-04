# 3D Aircraft Tracking with an Extended Kalman Filter

[MATLAB usage](matlab/README.md) · [MATLAB results](results/published_matlab/README.md) · [Process-noise comparison](results/published_matlab/real_data_validation/README.md) · [1,200-run benchmark](results/expanded_flights/README.md) · [Final report (PDF)](report/Mini_project_220350T.pdf)

**EN4594 Autonomous Systems mini project, University of Moratuwa, Semester 07**

This project tracks an aircraft in three dimensions from noisy radar measurements using an **Extended Kalman Filter (EKF)** written in MATLAB. A ground radar reports only **range, azimuth and elevation**. The EKF turns those polar measurements into a smooth estimate of the aircraft's **3D position and velocity** and reports how uncertain that estimate is.

<p align="center">
  <img src="results/published_matlab/turn_seed42/trajectory_3d.png" width="48%" alt="EKF tracking a simulated aircraft through a turn and climb">
  <img src="results/published_matlab/real_data_validation/belevingsvlucht_3600s_q10/trajectory_3d.png" width="48%" alt="EKF tracking a recorded flight path">
</p>
<p align="center"><sub><b>Left:</b> simulated turn and climb. <b>Right:</b> recorded Belevingsvlucht flight path (60–70 min window, q = 10). Black is the truth or reference, grey dots are converted radar measurements, blue is the EKF estimate and the star is the radar.</sub></p>

---

## Contents

- [Why an EKF?](#why-an-ekf)
- [Method](#method)
- [Repository layout](#repository-layout)
- [Running the code](#running-the-code)
- [Results](#results)
- [Evaluation metrics](#evaluation-metrics)
- [Data sources and limitations](#data-sources-and-limitations)

---

## Why an EKF?

The aircraft's motion is easy to describe in Cartesian coordinates (east, north, up). The radar, however, measures in spherical coordinates:

$$
r = \sqrt{e^2+n^2+u^2},\qquad
\theta = \operatorname{atan2}(n,\,e),\qquad
\phi = \operatorname{atan2}\!\left(u,\,\sqrt{e^2+n^2}\right)
$$

This measurement function is **nonlinear**, so a standard linear Kalman filter cannot be used directly. The EKF linearizes the measurement function around the current estimate at every step. Angular noise also matters: a 0.5° bearing error at 30 km range moves the measured position by roughly 260 m sideways. Converting raw measurements directly to Cartesian coordinates therefore gives a noisy track, and the filter has to smooth it.

## Method

### State and motion model

The state contains 3D position and velocity in a local east–north–up (ENU) frame with the radar at the origin:

$$
\mathbf{x} = [\,e,\; n,\; u,\; v_e,\; v_n,\; v_u\,]^\top
$$

The prediction uses a **constant-velocity (CV) model** with continuous white-acceleration process noise of spectral density $q$ (m²/s³). Here $\Delta t$ is the actual time between samples, so the filter handles irregular timestamps:

$$
F = \begin{bmatrix} I_3 & \Delta t\, I_3 \\ 0 & I_3 \end{bmatrix},\qquad
Q = q\begin{bmatrix} \tfrac{\Delta t^3}{3} I_3 & \tfrac{\Delta t^2}{2} I_3 \\ \tfrac{\Delta t^2}{2} I_3 & \Delta t\, I_3 \end{bmatrix}
$$

`q` controls how much the filter expects the aircraft to deviate from straight-line flight. A small `q` gives smooth estimates that lag behind turns. A large `q` follows manoeuvres faster but lets more measurement noise through.

### Measurement model

The radar measures $\mathbf{z} = [r,\ \theta,\ \phi]^\top$ with independent Gaussian noise:

| Quantity | Standard deviation |
| --- | --- |
| Range $r$ | 50 m |
| Azimuth $\theta$ | 0.5° |
| Elevation $\phi$ | 0.5° |

The Jacobian $H = \partial h / \partial \mathbf{x}$ is derived analytically in [`radar_model.m`](matlab/radar_model.m).

### Filter steps

| Step | What happens | Where |
| --- | --- | --- |
| **Initialization** | The first two radar returns are converted to Cartesian positions. Their difference gives the initial velocity. The initial covariance includes the correlation between position and velocity that this creates. | [`run_filters.m`](matlab/run_filters.m), [`convert_radar.m`](matlab/convert_radar.m) |
| **Predict** | $\hat{\mathbf{x}} \leftarrow F\hat{\mathbf{x}}$, $P \leftarrow FPF^\top + Q$ using the real $\Delta t$ | [`cv_model.m`](matlab/cv_model.m) |
| **Innovation** | $\nu = \mathbf{z} - h(\hat{\mathbf{x}})$, with the azimuth difference wrapped to $(-\pi, \pi]$ so it stays correct across the ±180° boundary | [`wrap_angle.m`](matlab/wrap_angle.m) |
| **Update** | $S = HPH^\top + R$, $K = PH^\top S^{-1}$, $\hat{\mathbf{x}} \leftarrow \hat{\mathbf{x}} + K\nu$ | [`run_filters.m`](matlab/run_filters.m) |
| **Covariance** | Joseph form $P \leftarrow (I-KH)P(I-KH)^\top + KRK^\top$, then symmetrized, which keeps $P$ symmetric and positive semi-definite | [`run_filters.m`](matlab/run_filters.m) |
| **Missing data** | When no measurement arrives (for example during a radar outage), the filter only predicts and the uncertainty grows until measurements return | [`run_filters.m`](matlab/run_filters.m) |

---

## Repository layout

```
.
├── matlab/                       MATLAB implementation, checks and entry points
│   ├── run_project.m             Main entry point: simulate → filter → evaluate → plot
│   ├── run_real_data_validation.m  q = 1 vs q = 10 comparison on recorded flights
│   ├── run_checks.m              Unit and consistency checks
│   ├── tracking_config.m         Noise settings, q and default seed
│   ├── generate_truth.m          Simulated straight / turn / climb trajectories
│   ├── generate_radar.m          Synthetic noisy radar observations (+ outage)
│   ├── load_flight_reference.m   Loads a prepared recorded-flight reference
│   ├── cv_model.m                Constant-velocity F and Q
│   ├── radar_model.m             h(x) and analytical Jacobian H
│   ├── convert_radar.m           Polar → Cartesian conversion with covariance
│   ├── run_filters.m             The EKF itself
│   ├── evaluate_tracking.m       RMSE, NIS and NEES
│   └── plot_tracking.m           3D trajectory and error/NIS figures
├── results/
│   ├── published_matlab/         Plots and metrics from 13 MATLAB runs
│   └── expanded_flights/         All 1,200 benchmark metric rows, summary and protocol
└── report/
    └── Mini_project_220350T.pdf  Final submission report
```

---

## Running the code

**Requirements:** MATLAB only. No specialized toolboxes are needed. MATLAB Online and MATLAB Drive also work.

Open the repository, set the Current Folder to `matlab/` and run:

```matlab
run_checks                              % sanity and consistency checks

result = run_project('straight');       % straight, level flight
result = run_project('turn');           % turn followed by a climb
result = run_project('dropout');        % same manoeuvre with a radar outage
```

The full signature is `run_project(scenario, seed, makePlots, flight)`, with defaults `('turn', 42, true, 'belevingsvlucht')`. To run without figures:

```matlab
result = run_project('turn', 42, false);
```

Outputs are written to `results/matlab/`, separate from the published results. The 3D figure can be rotated and zoomed to inspect the track.

> **Recorded-flight replay** (`run_project('replay', ...)` and `run_real_data_validation`) requires prepared reference files under `data/`. These files are **not** included in this repository. The simulation scenarios and `run_checks` work without them. See [matlab/README.md](matlab/README.md).

---

## Results

All results use seed 42 for the simulated scenarios. The first two measurements initialize the filter and are not scored.

### 1. Simulated scenarios: the EKF against raw radar

| Scenario | EKF position RMSE | Raw radar RMSE | Error reduction | EKF velocity RMSE | Mean NIS (ideal ≈ 3) | Mean NEES (ideal ≈ 6) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Straight flight | **124.8 m** | 575.1 m | 78 % | 5.4 m/s | 3.12 | 2.83 |
| Turn + climb | **190.7 m** | 528.9 m | 64 % | 13.1 m/s | 3.39 | 10.35 |
| Turn + radar outage | **246.1 m** | 535.1 m | 54 % | 15.4 m/s | 3.42 | 11.36 |

<sub>Raw RMSE uses only the times when a measurement exists. In the outage scenario, the EKF figure also includes the gap, where the filter only predicts.</sub>

- **Straight flight** matches the constant-velocity assumption. The EKF reduces position error by about 4.6× and stays consistent: NIS is close to 3 and NEES is below 6, so the reported covariance is, if anything, slightly cautious.
- **Turn + climb** breaks the constant-velocity assumption. The estimate lags behind during the manoeuvre, so error rises temporarily and NEES goes above 6. The filter is then more confident than it should be. It recovers once the aircraft is flying straight again.

<p align="center">
  <img src="results/published_matlab/straight_seed42/trajectory_3d.png" width="48%" alt="Straight-flight trajectory">
  <img src="results/published_matlab/turn_seed42/errors_nis.png" width="48%" alt="Turn scenario: position error and NIS over time">
</p>
<p align="center"><sub><b>Left:</b> straight-flight tracking. <b>Right:</b> turn scenario. Position error peaks during the turn at about 200–250 s, and NIS spikes at the same time.</sub></p>

### 2. Radar outage (200–220 s)

During the outage the EKF keeps predicting with the constant-velocity model. While the aircraft turns, the prediction drifts away from the true path, so error grows to about 1.4 km. When measurements return, the first innovation is large (high NIS), the filter corrects quickly, and the error settles back to the normal level.

<p align="center">
  <img src="results/published_matlab/dropout_seed42/trajectory_3d.png" width="48%" alt="Outage scenario trajectory">
  <img src="results/published_matlab/dropout_seed42/errors_nis.png" width="48%" alt="Outage scenario: error and NIS">
</p>

### 3. Recorded flights: choosing the process noise `q`

Two recorded flight paths (Belevingsvlucht and Texas) were used as reference trajectories. Synthetic radar measurements were generated from them, and the EKF was run with the **same measurements** at `q = 1` and `q = 10`:

| Flight | Window | Raw RMSE | EKF RMSE (q = 1) | EKF RMSE (q = 10) | NIS (q = 1) | NIS (q = 10) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Belevingsvlucht | 30–40 min | 551.8 m | 332.0 m | **191.9 m** | 6.45 | 4.15 |
| Belevingsvlucht | 60–70 min | 216.8 m | 287.0 m | **118.2 m** | 8.40 | 3.82 |
| Texas | 30–40 min | 501.8 m | 558.2 m | **393.5 m** | 36.26 | 6.48 |
| Texas | 60–70 min | 487.0 m | 666.5 m | **365.4 m** | 30.35 | 5.30 |

Real aircraft manoeuvre more than `q = 1` allows. With `q = 1`, NIS is far above 3 and in three of the four windows the EKF is *worse* than raw radar. Raising the process noise to `q = 10` lowers RMSE in every window and brings NIS much closer to its expected value.

<p align="center">
  <img src="results/published_matlab/real_data_validation/texas_1800s_q1/errors_nis.png" width="48%" alt="Texas 30-40 min, q=1">
  <img src="results/published_matlab/real_data_validation/texas_1800s_q10/errors_nis.png" width="48%" alt="Texas 30-40 min, q=10">
</p>
<p align="center"><sub>Texas, 30–40 min window. <b>Left:</b> q = 1. <b>Right:</b> q = 10. The same measurements are used in both runs.</sub></p>

All eight runs, with their estimate histories, are in [`results/published_matlab/real_data_validation/`](results/published_matlab/real_data_validation/README.md).

### 4. 1,200-run benchmark on ten flights

To check that these findings hold beyond two flights, the report evaluates **10 recorded flights × 3 ten-minute windows × 20 noise seeds × 2 `q` values = 1,200 EKF runs**. Eight of the ten flights were not used for tuning. Mean position RMSE per flight:

| Flight | Raw RMSE | EKF (q = 1) | EKF (q = 10) |
| --- | ---: | ---: | ---: |
| belevingsvlucht | 377.8 m | 292.3 m | **163.5 m** |
| texas | 461.9 m | 563.7 m | **405.9 m** |
| dreamliner_boeing | 934.4 m | **635.8 m** | 796.0 m |
| easter_rabbit | 189.8 m | **145.2 m** | 145.3 m |
| qantas747 | 191.2 m | 400.4 m | **203.6 m** |
| thankyou | 242.4 m | 229.5 m | **188.1 m** |
| brussels_ils | 258.8 m | 365.0 m | **195.9 m** |
| cardiff | 176.4 m | 341.6 m | **163.7 m** |
| kota_kinabalu | 238.7 m | 414.2 m | **211.4 m** |
| ign_mercantour | 318.5 m | 1905.8 m | **1206.7 m** |
| **Macro average** | **339.0 m** | **529.4 m** | **368.0 m** |

`q = 10` gives lower RMSE than `q = 1` for 8 of the 10 flights, but no single fixed `q` works for every flight. On some flights (for example `ign_mercantour`, `qantas747` and `cardiff`), manoeuvres exceed what a constant-velocity model can follow, and the EKF can be worse than the raw measurements. These outcomes are reported honestly rather than removed. Every run's metrics are in [`results/expanded_flights/trials.csv`](results/expanded_flights/README.md).

### Key takeaways

1. When the constant-velocity assumption holds, the EKF reduces position error by **54–78 %** compared with raw radar and gives a consistent uncertainty estimate.
2. Manoeuvres and outages are where the CV model breaks down. Error and NIS rise, and the filter recovers once straight flight or measurements return.
3. The **process-noise level `q` is the most important tuning parameter**. NIS shows whether `q` is too small, without needing ground truth.
4. A single fixed `q` cannot cover every flight. Adaptive process noise or a multiple-model approach (for example IMM) would be the natural next step.

---

## Evaluation metrics

| Metric | Meaning |
| --- | --- |
| **Position RMSE** | Root-mean-square 3D distance between the estimate and the truth or reference. The report also gives horizontal and vertical components. |
| **Raw RMSE** | The same error for radar measurements converted directly to Cartesian coordinates. This is the "no filter" baseline. |
| **NIS** (Normalized Innovation Squared) | $\nu^\top S^{-1} \nu$. For a correctly tuned filter with three measured quantities, the average is about **3**. Much higher means the filter is overconfident, for example because `q` is too small. It does not need ground truth. |
| **NEES** (Normalized Estimation Error Squared) | $\tilde{\mathbf{x}}^\top P^{-1} \tilde{\mathbf{x}}$ over the six states. The average should be about **6**. It is computed only in simulation, where the true velocity is known. |

---

## Data sources and limitations

- Recorded flight paths come from the sample collection in Xavier Olive's [`traffic`](https://traffic-viz.github.io/data_sources/samples.html) library (pinned at commit `1d34bad4ec54cd27b75952d67302f918a836acbd`). Raw downloads, prepared inputs and MAT files are **not** redistributed. Only metrics, figures and the eight comparison estimate histories are published.
- **All radar measurements are synthetic.** Recorded positions are used as reference trajectories. Their altitude datum is unverified, and the local horizontal coordinates are approximate.
- Recorded flights have no exact velocity truth, so velocity RMSE and NEES are given only for the simulated scenarios.
- The 1,200-run benchmark is published as metric tables (`trials.csv`, `summary.json`, `protocol.json`). A MATLAB batch driver for all 1,200 runs is not currently included.
- Only an EKF is implemented. The comparison baselines are raw measurements and different EKF settings.

For the full derivation, experiment design and discussion, see the **[final report](report/Mini_project_220350T.pdf)**.
