# Cross Spectral Relation Network for Event-Based Remote Wind State Estimation

**EVMars-Env · ICASSP 2027**

This repository hosts the supplementary material for *Cross Spectral Relation Network for Event-Based Remote Wind State Estimation* and serves as the project page for the EVMars-Env benchmark. The task is to estimate wind speed and horizontal wind direction at a separate reference sensor using event camera observations of wind-driven sand.

The dataset and evaluation assets are not yet published in this repository. Release files and access instructions will appear here when they are ready.

## 1. Experimental apparatus and acquisition conditions

The event camera is mounted on a mobile robotic platform. The blower directs airflow past the reference anemometer and carries sand into the camera’s field of view. The blower and anemometer both sit outside the field of view.

Data were collected over multiple days in a dedicated indoor experimental facility. The blower was repositioned after every three recordings, and the experimental setup was rearranged for each acquisition condition. Multiple independent repetitions were conducted for each airflow mode.

The same type of fine sand was used throughout data collection. All recordings were acquired under natural illumination, primarily during daytime, with some collected in the evening. Artificial illumination was avoided because its temporal flickering can induce substantial irrelevant events. Illumination intensity was not deliberately controlled or varied.

![Top view showing the airflow path, the fixed 2.5 m camera–anemometer separation, and the 3, 4, or 5 m distance from the platform to the dust source](Picture/acquisition-setup.png)

| Instrument or parameter | Specification |
| --- | --- |
| Event camera | DVS346 Color |
| Camera resolution | 346 × 260 pixels |
| Camera field of view | Approximately 100° |
| Reference sensor | RS-CFSFX-N01-3H-CP ultrasonic anemometer |
| Wind speed measurement | 0–40 m/s range, 0.01 m/s resolution, ±(0.5 m/s + 2% of full scale) accuracy |
| Wind direction measurement | 0–360° range, 1° resolution, ±3° accuracy |
| Reference sensor sampling rate | 1 Hz |
| Camera-to-anemometer separation | Fixed at 2.5 m |
| Dust-source distance | 3, 4, or 5 m from the robotic platform |

| Front view of the camera platform | Reference wind sensor |
| --- | --- |
| <img src="Picture/platform-front-view.jpg" alt="Front view of the camera platform" width="310"> | <img src="Picture/wind-state-sensor.jpg" alt="Reference wind sensor" width="230"> |

<img src="Picture/platform-side-view.jpg" alt="Side view of the camera platform" width="680">

<img src="Picture/airflow-blower.jpg" alt="Handheld blower used to generate airflow during data collection" width="680">

Handheld blower used to generate airflow during data collection.

<img src="Picture/dust-test.jpg" alt="Wind-driven dust in the acquisition scene" width="680">

## 2. Remote wind-state estimation task

The task is to estimate the wind vector at the reference anemometer using only event camera observations. We study this approach to remote wind-state sensing under simulated conditions relevant to future planetary exploration.

### Physical basis and spatial setup

Airflow moves dust through the camera’s field of view. Moving dust changes the brightness at individual pixels, which triggers events. The spatial and temporal patterns of these events provide indirect cues about the airflow driving the visible dust.

The camera observes dust motion across its field of view, while the reference sensor measures wind at a single location. The benchmark pairs these two observations in time. Airflow can vary across space, so the benchmark does not assume that the wind is uniform across the observed region or that image motion corresponds point by point to the reference reading. The prediction target is the wind state at the reference sensor.

The event camera and reference anemometer are separated by a fixed distance of 2.5 m. Across recordings, the distance from the dust source to the robotic platform varies among 3, 4, and 5 m.

For a target timestamp, the model receives only events recorded up to that time. The reference measurement at that timestamp defines the prediction target.

| Data | Fields | Role in the benchmark |
| --- | --- | --- |
| Camera events | Timestamp in microseconds, pixel coordinates `x` and `y`, and binary polarity | Model input |
| Reference wind measurements | Sampling time, wind speed in m/s, and horizontal direction in degrees | Prediction targets |

## 3. Dataset scale and coverage

EVMars-Env Benchmark-v2 contains 175 continuous event-camera recordings, 16,574,287 raw asynchronous events, and 6,250 labeled timestamps. Each labeled timestamp corresponds to one reference sensor reading containing both wind speed and horizontal wind direction.

| Split | Recordings | Labeled timestamps | Raw events | Direction-valid targets |
| --- | ---: | ---: | ---: | ---: |
| Train | 118 | 4,205 | 13,525,307 | 3,724 |
| Validation | 30 | 1,108 | 888,180 | 994 |
| Held-out test | 27 | 937 | 2,160,800 | 842 |
| Total | 175 | 6,250 | 16,574,287 | 5,560 |

The event camera resolution is 346 × 260 pixels. Reference wind speeds range from 0 to 8.71 m/s, with a median of 2.34 m/s.

Recorded horizontal directions span 0° to 329°. Direction evaluation uses the 5,560 targets with reference wind speed of at least 0.2 m/s. The dataset and evaluation assets will be shared through this repository at release.

### Wind Speed Label Distribution

In EVMars-Env Benchmark-v2, wind speed labels range from 0 to 7.86 m/s in the training split and from 0 to 8.71 m/s in the validation split. The smallest nonzero label is 0.50 m/s in both splits. Each labeled endpoint contributes one reference wind speed to the statistics.

| Split | Recordings | Labels | Mean ± SD (m/s) | Median (m/s) | 95th percentile (m/s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Train | 118 | 4,205 | 2.390 ± 1.504 | 2.380 | 5.028 |
| Validation | 30 | 1,108 | 2.222 ± 1.436 | 2.155 | 4.590 |

Percentages are computed within each split. Zero wind speed is reported separately.

| Wind speed (m/s) | Training labels (%) | Validation labels (%) |
| --- | ---: | ---: |
| 0 | 481 (11.44%) | 114 (10.29%) |
| (0, 1) | 323 (7.68%) | 91 (8.21%) |
| [1, 2) | 880 (20.93%) | 282 (25.45%) |
| [2, 3) | 1,196 (28.44%) | 361 (32.58%) |
| [3, 4) | 692 (16.46%) | 168 (15.16%) |
| [4, 5) | 412 (9.80%) | 52 (4.69%) |
| ≥5 | 221 (5.26%) | 40 (3.61%) |

## 4. Measured wind speed under three airflow modes

The figure shows three real wind-speed traces, one per recorded airflow mode. All three examples come from the same acquisition batch at a dust-source distance of 3 m. Each dot is an instantaneous reference sensor reading within the corresponding event recording. The x-axis uses elapsed time from the first camera event, and all panels share the same axes.

![Measured reference wind speed for Mode 1 (Low → Medium → High), Mode 2 (High → Medium → Low), and Mode 3 (Low → High → Low)](Picture/measured-wind-modes.png)

Low, Medium, and High denote the sequence of wind-speed levels in each mode.

These acquisition examples illustrate within-recording wind variation for the three mode IDs.

## 5. Timestamp alignment

All acquisition devices are connected to the same local network and synchronize their clocks using the Network Time Protocol (NTP). The reference anemometer samples at 1 Hz. Its measurement timestamps define the prediction targets and provide the times at which the event history is matched to the reference measurements.

In daytime preprocessing, each sensor file is cropped at the sample nearest to the first recorded camera event. The alignment manifest stores the signed difference between those timestamps as a pairing diagnostic. The residual clock synchronization error was not independently measured.

## 6. Recording-level split independence

The dataset is partitioned at the recording level into training, validation, and test sets. Recordings from the same acquisition day or batch are assigned exclusively to a single split. Consequently, neither overlapping temporal windows from the same recording nor recordings from the same acquisition batch are shared across splits. Acquisition dates and batches can be traced through the original filenames and acquisition logs.

## 7. Condition-wise evaluation

The nine acquisition conditions combine three blower modes with three dust-source distances. The camera-to-anemometer separation is 2.5 m in all nine conditions. The full-dataset counts describe coverage, while the test counts are the denominators for condition-wise performance.

| Mode | Dust-source distance (m) | All recordings | All targets | Test recordings | Test targets | Direction-valid test targets |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 3 | 20 | 721 | 5 | 180 | 140 |
| 1 | 4 | 20 | 646 | 4 | 97 | 96 |
| 1 | 5 | 23 | 749 | 4 | 135 | 114 |
| 2 | 3 | 18 | 631 | 2 | 74 | 66 |
| 2 | 4 | 16 | 545 | 2 | 73 | 71 |
| 2 | 5 | 19 | 684 | 2 | 74 | 74 |
| 3 | 3 | 22 | 905 | 4 | 159 | 149 |
| 3 | 4 | 18 | 674 | 2 | 67 | 60 |
| 3 | 5 | 19 | 695 | 2 | 78 | 72 |

## 8. Training and model reproducibility

### Training protocol

All methods use the same recording-level split: 118 training recordings with 4,205 prediction endpoints and 30 validation recordings with 1,108 endpoints. Each prediction uses up to four seconds of events preceding its target timestamp and produces one two-dimensional wind-state estimate. All models except the event point-cloud baseline organize the history into up to 80 slices of 50 ms.

All runs use distributed training on two GPUs, FP32, an effective global batch size of 8, and gradient-norm clipping at 5.0. Early-stopping patience was set before training.

| Model or stage | Optimizer | Learning rate / weight decay | Batch per GPU × accumulation | Patience | LR schedule | Completed / selected epoch |
| --- | --- | --- | --- | ---: | --- | --- |
| Ours, teacher | AdamW | 3e-4 / 1e-4 | 4 × 1 | 6 | None | 18 / 12 |
| Ours, student | AdamW | 3e-4 / 1e-4 | 4 × 1 | 6 | None | 10 / 4 |
| S-Mamba-EW | Adam | 1e-4 / 0 | 4 × 1 | 4 | None | 9 / 5 |
| EventMamba-EW | Adam | 1e-3 / 1e-4 | 1 × 4 | 4 | Cosine annealing, T_max = 15 | 11 / 7 |
| PIV-Transformer-EW | AdamW | 3e-4 / 1e-4 | 4 × 1 | 6 | None | 10 / 4 |
| Student Only | AdamW | 3e-4 / 1e-4 | 4 × 1 | 6 | None | 10 / 4 |
| Ours without MRC, teacher | AdamW | 3e-4 / 1e-4 | 4 × 1 | 6 | None | 23 / 17 |
| Ours without MRC, student | AdamW | 3e-4 / 1e-4 | 4 × 1 | 6 | None | 10 / 4 |

AdamW uses β = (0.9, 0.999) for the full model and its ablations. PIV-Transformer-EW excludes biases and one-dimensional parameters from weight decay. Teacher checkpoints are selected by mean squared error in the normalized two-dimensional wind vector, with equal weight per validation recording. Student and external-baseline checkpoints are selected by two-dimensional Gaussian negative log-likelihood (NLL), also with equal weight per validation recording.

### Full model (Ours)

**Teacher.** At the end of each 50 ms slice, the teacher reads a 400 ms regional event history divided into forty 10 ms bins. A 4 × 4 grid defines 24 directed edges to right and lower neighbors. The spectral estimate uses three discrete prolate spheroidal sequence tapers with a time-bandwidth product of 2 and keeps six frequencies (2.5, 5, 7.5, 10, 12.5, and 15 Hz). The teacher selects 576 of the 784 spectral features per slice: 432 normalized complex cross-spectral components and magnitude-squared coherence features, plus 144 valid-support descriptors. Spectral normalization is fitted on the training split.

The relation encoder has widths 576 → 128 → 32, with GELU and layer normalization. Concatenating the last valid slice and the mean of valid slices yields a 64-dimensional summary. A 64 → 64 → 2 head predicts the wind vector. The teacher loss combines half the squared wind-vector error with 0.10 times the multitaper re-estimation consistency (MRC) term. MRC randomly drops one of the three tapers and compares the resulting 32-dimensional representation with the stop-gradient full-taper representation at each valid slice.

**Student event branch.** Each slice is a 10 × 64 × 64 event voxel tensor with five temporal bins and two polarities. A per-voxel log1p transform precedes three stages with 3 × 3 convolutions and residual blocks, widths 10 → 32 → 64 → 128, strides 1, 2, and 2, eight-group normalization, and GELU. Global average pooling and a projection give a 128-dimensional feature.

**Student local spectral branch.** The first 432 cross-region channels of the 784-dimensional interface are zeroed. The other 352 channels are retained and the masked input passes through a 784 → 256 → 128 → 128 projection. During fusion, the spectral branch may be scaled down so that its root-mean-square amplitude is at most half that of the event branch. Invalid spectral slices are excluded.

**Student temporal model and output.** The student uses an 80 × 128 learned position table and a six-layer causal temporal convolutional network with kernel width 3 and dilations 1, 2, 4, 8, 16, and 32. The last valid slice and the mean of valid slices form a 256-dimensional summary. A 256 → 128 → 64 shared head predicts a two-dimensional wind-vector mean and one isotropic variance. The variance is constrained by softplus + 10⁻⁶.

**Teacher guidance and student loss.** A 256 → 128 → 64 projection maps the student summary to the frozen teacher summary. Their mean squared error is weighted by 0.02. The event encoder and position table are initialized from the historical event baseline and remain trainable. The teacher and guidance projection are used only during training. At inference the student uses event-derived inputs, including local spectral features. It excludes cross-region cross-spectra and the experimental distance.

The student objective is half the squared wind-vector error plus the variance term and the weighted guidance term. The variance term is `log(s²) + ‖y − μ‖²/(2s²)`. Both the residual and the shared features entering the variance head are detached for this term, so its gradients update the variance path only.

### External baselines and task adaptations

| Baseline | Architecture and inputs | Adaptation to wind prediction |
| --- | --- | --- |
| S-Mamba-EW | Same event encoder architecture as the full student. An inverted embedding treats the 128 latent channels as tokens and maps the 80 time values of each token to width 512. Three bidirectional state-space layers use model width 512, state size 16, internal convolution width 2, expansion factor 1, feed-forward width 512, and dropout 0.1. Input normalization in the original model is disabled. | Zeroes the invalid history prefix and omits calendar features. The original multistep head is replaced by pooling over latent-channel tokens, concatenating the standardized distance, and a 513 → 128 → 64 → 3 Gaussian head. Trainable parameters: 7,284,195. |
| EventMamba-EW | A 3 × 2,048 point cloud uses normalized time, x, and y over four causal seconds and omits polarity. Points are sampled without replacement in temporal order when enough events are present and repeated when needed. The v2 backbone uses widths 3 → 32 → 64 → 128 → 256 with 1,024, 512, and 256 sample centers across three stages and 24 neighbors per center. It uses local convolutions, attention pooling, and v2 bidirectional state-space modules. | Replaces the classification head with a 256-dimensional global attention summary, standardized distance, and a 257 → 128 → 64 → 3 Gaussian head. Trainable parameters: 877,447. |
| PIV-Transformer-EW | At the end of each 50 ms slice, regional correlation estimates motion from the preceding 200 ms of events at 260 × 346 resolution, using 32 × 32 blocks with 16-pixel overlap. Its 4 × 15 × 20 field contains horizontal and vertical velocity, confidence, and validity. Only the velocity channels are divided by the training-set scale of 170.000473. A 4 → 32 → 64 → 128 convolutional encoder with strides 1, 2, and 2 feeds an 80 × 128 learned position table, a 16-dimensional time-age encoding, a distance embedding, and four causal attention blocks. Each block has four heads, hidden width 128, feed-forward width 512, and dropout 0.1. | Applies causal attention to the valid history suffix. The last valid slice, the mean of valid slices, and the 128-dimensional distance embedding feed a 384 → 128 → 3 Gaussian head. Trainable parameters: 970,561. The reported configuration and results are from run 3. |

All three external baselines predict a two-dimensional mean and a shared variance and directly optimize Gaussian NLL in normalized wind-vector space. Evaluation uses the same training-set wind-vector normalization for all methods. The mean vector is converted back to physical units before computing wind speed, and the variance is multiplied by the square of the shared scale. The external baselines receive the standardized dust-source distance. The full model and its ablations do not use distance as input.
