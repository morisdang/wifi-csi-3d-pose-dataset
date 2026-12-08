# XRoom: Wi-Fi CSI and 3D Pose Dataset

[Project page](https://morisdang.github.io/RecallPose/) · [Code (RecallPose)](https://github.com/morisdang/RecallPose)

<p align="center">
  <img src="assets/xroom_focus_a09.gif" alt="One XRoom recording, a left front lunge of participant S01, shown as the camera image with the face blurred, the depth image, the 3D reference pose and the Wi-Fi CSI amplitude of three receive antennas" width="960">
  <br><em>One XRoom recording (S01, A09 left front lunge): camera image with the face blurred, depth image, 3D reference pose in camera coordinates, and CSI amplitude of the three receive antennas.</em>
</p>

<p align="center">
  <img src="assets/xroom_actions.gif" alt="Grid of nine XRoom actions of participant S01, each shown as the Wi-Fi CSI amplitude and the 3D reference pose" width="960">
  <br><em>Nine XRoom actions of participant S01: CSI amplitude of the first receive antenna, and the 3D reference pose in camera coordinates (first 12 s of each recording).</em>
</p>

**Download:** https://huggingface.co/datasets/damnguyenquynhhoa/XRoom

The data are hosted on Hugging Face as three archives, one per participant (about 430 MB each, 1.3 GB total). Unzip all three into one folder named `XRoom/`:

```bash
huggingface-cli download damnguyenquynhhoa/XRoom --repo-type dataset --local-dir XRoom_zip
cd XRoom_zip && sha256sum -c SHA256SUMS.txt && mkdir -p ../XRoom && for f in XRoom_S0*.zip; do unzip -q "$f" -d ../XRoom; done
```

XRoom is a Wi-Fi channel state information (CSI) and 3D human pose dataset recorded in a laboratory room distinct from the four MM-Fi environments. Three participants (two men, one woman) each performed all 27 MM-Fi actions, giving 81 recordings and 24,057 synchronized frames. Setup, synchronization and reference-pose labeling follow MM-Fi, and the file layout mirrors MM-Fi, so MM-Fi data loaders can read XRoom with only the root path changed.

XRoom is the self-collected target dataset of the paper *RecallPose: Label-Free Wi-Fi 3D Pose Adaptation via Action-Guided CSI–Pose Retrieval*.

## Collection setup

<p align="center">
  <img src="assets/setup.png" alt="XRoom collection room with the transmitter, the receiver with the reference camera, and the device placement" width="900">
  <br><em>Data-collection setup and device placement. (a) Room photograph with an indicative subject position, (b) Netgear WNDR4300 transmitter, (c) TP-Link TL-WDR4300 (N750) receiver and Intel RealSense D435i camera for reference poses, and (d) floor plan. The shaded area is the camera's field of view.</em>
</p>

| Item | Value |
|---|---|
| Transmitter | Netgear WNDR4300 |
| Receiver | TP-Link TL-WDR4300 (N750) |
| CSI tool | Atheros CSI Tool on OpenWrt |
| Band | 5 GHz, channel 36, 40 MHz |
| Antennas | 1 transmit, 3 receive |
| Subcarriers | 114 per antenna pair |
| CSI stream | about 100 Hz; 10 packets per frame (0.1 s) |
| Reference camera | Intel RealSense D435i, 30 fps, co-located with the receiver |
| Geometry | subject on the Tx–Rx line, 0.75 m from Tx and 3.0 m from Rx; both devices at 0.75 m height |

The receiver router timestamps each CSI frame and ROS timestamps each camera frame. The two devices are synchronized before recording. The 3D reference poses are obtained from the RGB-D stream and manually reviewed.

## Contents

| | |
|---|---|
| Participants | 3 (`S01`–`S03`) |
| Actions | 27 (`A01`–`A27`, MM-Fi action set) |
| Recordings | 81 (one per participant and action) |
| Frames | 24,057 (per-recording counts in `recordings.csv`) |

## Layout

```
S01/
  A01/
    wifi-csi/frame001.mat ...   # CSI, one file per frame
    rgb/frame001.npy ...        # 2D keypoints in the color image, (17, 2) pixels
    ground_truth.npy            # 3D reference poses, (frames, 17, 3) metres
    alignment.csv               # per-frame CSI / camera timestamps and matching
    meta.json                   # joint names, coordinate frame, units, label notes
    camera.json                 # RealSense intrinsics and depth-to-color extrinsics
  A02/ ...
S02/ ...
S03/ ...
```

The folder name `rgb/` follows MM-Fi, where it holds 2D keypoints. XRoom does not include RGB images, depth frames or videos.

### CSI (`wifi-csi/frameNNN.mat`)

| Key | Shape | Description |
|---|---|---|
| `CSIamp` | (3, 114, 10) | amplitude, receive antenna × subcarrier × packet |
| `CSIphase` | (3, 114, 10) | phase, same layout |
| `SampleTimeSeconds` | (1, 10) | packet timestamps |
| `PacketCount` | (1, 10) | raw packets merged into each sample |
| `InterpolatedSamples` | (1, 10) | 1 where a sample was interpolated |
| `RepairedValues` | (3, 114, 10) | 1 where a value was repaired |
| `SamplingRateHz`, `AveragingWindowMs`, `MaxInterpolationGapMs`, `Segment` | scalars | resampling settings |

`CSIamp` and `CSIphase` match the MM-Fi keys and shapes.

### 3D poses (`ground_truth.npy`)

Float32 array of shape (frames, 17, 3) in metres, in the color-camera frame (x right, y down, z forward). Frame *i* of `ground_truth.npy` corresponds to `wifi-csi/frame{i+1:03d}.mat` and `rgb/frame{i+1:03d}.npy`. Joint order:

```
0 pelvis, 1 right_hip, 2 right_knee, 3 right_ankle, 4 left_hip, 5 left_knee, 6 left_ankle,
7 spine, 8 thorax, 9 nose_neck, 10 head, 11 left_shoulder, 12 left_elbow, 13 left_wrist,
14 right_shoulder, 15 right_elbow, 16 right_wrist
```

## Actions

| ID | Action | ID | Action | ID | Action |
|---|---|---|---|---|---|
| A01 | Stretching and relaxing | A10 | Right front lunge | A19 | Picking up things |
| A02 | Horizontal chest expansion | A11 | Both-side upper-limb extension | A20 | Throwing toward the left |
| A03 | Vertical chest expansion | A12 | Squat | A21 | Throwing toward the right |
| A04 | Twist left | A13 | Raise left hand | A22 | Kicking toward the left (right leg) |
| A05 | Twist right | A14 | Raise right hand | A23 | Kicking toward the right (left leg) |
| A06 | Mark time | A15 | Left side lunge | A24 | Body extension to the left |
| A07 | Left limb extension | A16 | Right side lunge | A25 | Body extension to the right |
| A08 | Right limb extension | A17 | Wave left hand | A26 | Jumping up |
| A09 | Left front lunge | A18 | Wave right hand | A27 | Bowing |

## Loading example

```python
import numpy as np
from scipy.io import loadmat

rec = "XRoom/S01/A01"
pose = np.load(f"{rec}/ground_truth.npy")           # (T, 17, 3)
csi = loadmat(f"{rec}/wifi-csi/frame001.mat")
amp, phase = csi["CSIamp"], csi["CSIphase"]          # (3, 114, 10) each
kp2d = np.load(f"{rec}/rgb/frame001.npy")           # (17, 2)
```

## Ethics

All participants gave informed consent. The release contains CSI and body keypoints only; no images, depth frames, videos or names are included.

## License

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0).

## Citation

```bibtex
@inproceedings{dam2027recallpose,
  title     = {RecallPose: Label-Free Wi-Fi 3D Pose Adaptation via Action-Guided CSI--Pose Retrieval},
  author    = {Dam, Quynh-Hoa N. and Nguyen, Phuc H. and Do, Cuong D. and Nguyen, Van Dinh},
  year      = {2027}
}
```

Please also cite MM-Fi, whose protocol and action set XRoom follows.
