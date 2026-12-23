<p align="center">
  <img src="assets/banner.svg" alt="Surgical Tool Segmentation" width="100%">
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/python-3-3776AB?logo=python&logoColor=white">
  <img alt="Mask R-CNN" src="https://img.shields.io/badge/model-Mask%20R--CNN-EE4C2C">
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-CLAHE-5C3EE8?logo=opencv&logoColor=white">
  <img alt="Vosk" src="https://img.shields.io/badge/voice-Vosk-0EA5E9">
  <img alt="Philips Hackathon" src="https://img.shields.io/badge/built%20at-Philips%20Hackathon-0B5ED7">
</p>

<p align="center">
  <b>Spot surgical tools in laparoscopic frames, mask them, and clear surgical smoke from the view.</b><br>
  Built for the Philips Hackathon, theme "AI in Healthcare".
</p>

---

## The problem

In robotic laparoscopic surgery the camera sees a narrow, often smoky field, and the surgeon gets little touch feedback. Tools can damage tissue, or each other, when they are hard to see. This project finds every surgical tool in a frame, paints a mask over it, and can measure the gap between two tools, so the surgeon sees them clearly.

<p align="center">
  <img src="assets/pipeline-result.png" alt="Input frame, CLAHE enhanced frame, and predicted tool mask" width="80%">
</p>

## Features

| Feature | How it works | Code |
|---|---|---|
| Tool segmentation | Mask R-CNN (matterport) fine-tuned from COCO weights on one class, `instrument` | `segmentation.py` |
| Contrast enhancement | CLAHE on the luma channel (YCrCb) before detection | `hisEqulColor` in `test.py` |
| De-smoking | Boundary-constraint dehazing (Meng et al., ICCV 2013): airlight, transmission, contextual refinement | `smoky.py`, `BoundCon.py`, `CalTransmission.py`, `removeHaze.py` |
| Tool distance | Midpoints of detected boxes joined with a line and labelled with an approximate distance in cm | `drawing` in `test.py` |
| Voice control | Offline speech recognition with Vosk (Indian English model), sent as text to a client over a local socket | `server.py` |
| Annotation tools | Converts labelme polygons to one COCO file | `labelme2coco.py` |

## Dataset in this repo

Real laparoscopic frames (640×480) labelled with labelme polygons. Top row: raw frames from `test/`. Bottom row: their hand-drawn `instrument` masks.

<p align="center">
  <img src="assets/annotated-samples.png" alt="Four test frames with their labelme instrument polygons overlaid" width="100%">
</p>

| Split | Frames | Annotation files |
|---|---|---|
| `train/` | 60 PNG + labelme JSON | `train.json` (COCO, 108 images, 146 instrument polygons) |
| `test/` | 11 PNG + labelme JSON | `test.json` (COCO, 11 images, 14 instrument polygons) |

The full dataset is on [Google Drive](https://drive.google.com/file/d/1ULlna-rv6yuvuefpigiEyHVZJaBMzDOw/view?usp=sharing).

## How it works

```mermaid
flowchart LR
    A[Laparoscopic frame] --> B[CLAHE<br/>contrast boost]
    A --> C[De-smoking<br/>boundary constraint]
    C --> B
    B --> D[Mask R-CNN<br/>instrument masks]
    D --> E[Masked frame]
    D --> F[Box midpoints<br/>tool to tool distance]
    V[Voice command<br/>Vosk] -. text over socket .-> E
```

`test.py` has five views, picked with `main(option)`:

| Option | View |
|---|---|
| 0 | Segmented frame |
| 1 | Enhanced frame with tool distances |
| 2 | De-smoked frame |
| 3 | De-smoked frame with tool distances |
| 4 | De-smoked and segmented frame |

## Quick start

> This was built in 2020 on matterport's Mask R-CNN, which needs TensorFlow 1.x and Keras 2.0.8 era packages. A Python 3.6 or 3.7 environment is the easiest way to run it.

1. Get Mask R-CNN and put this repo inside it:

   ```bash
   git clone https://github.com/matterport/Mask_RCNN.git
   cd Mask_RCNN && pip install -r requirements.txt && python setup.py install
   git clone https://github.com/Warlord437/Surgical-Image-Segmentation.git seggy
   ```

2. Download the [trained segmentation model](https://drive.google.com/file/d/1b-GjqWGGmFSU7gZdQiRFIGQXHwpPuJcC/view?usp=sharing) and, for voice control, the [Vosk Indian English model](https://alphacephei.com/vosk/models/vosk-model-en-in-0.4.zip) (unzip it as `model1`).

3. Edit the paths at the top of `segmentation.py` and `test.py` (`ROOT_DIR`, `model_path` and the input image) to match your machine.

4. Run it:

   ```bash
   python seggy/segmentation.py   # train: heads first, then all layers
   python seggy/test.py           # run one view, no voice needed
   python seggy/server.py         # voice commands over a local socket
   ```

## Known gaps

These are worth fixing before anyone else tries to run it:

- `smoky.py` imports `Airlight`, but `Airlight.py` is not in the repo, so the de-smoking views (options 2, 3 and 4) fail until it is added.
- The old README mentions `client.py` and a `SIETS` folder with `index.html`. Neither is in the repo.
- `extract_masks` builds masks at 600×800, while the frames in `train/` and `test/` are 640×480.
- Paths are hard-coded to the original laptops (`/home/soorya/...`, `/opt/lampp/...`).
- The distance label uses a fixed pixel to cm factor (0.0085), so it is a rough guide, not a measurement.

## Roadmap

From the team's hackathon write-up ([Philips Hackathon.pdf](Philips%20Hackathon.pdf)):

- [ ] Run enhancement and segmentation on live 3D surgical video
- [ ] Name each tool, not just tool or no tool
- [ ] A hybrid enhancer that combines several methods

And for the code itself:

- [ ] Add the missing `Airlight.py` and the client
- [ ] Move to a maintained Mask R-CNN (Detectron2 or torchvision)
- [ ] Replace hard-coded paths with command line arguments

## Credits

- [matterport/Mask_RCNN](https://github.com/matterport/Mask_RCNN)
- Meng et al., [Efficient Image Dehazing with Boundary Constraint and Contextual Regularization](https://www.cv-foundation.org/openaccess/content_iccv_2013/papers/Meng_Efficient_Image_Dehazing_2013_ICCV_paper.pdf), ICCV 2013
- [Vosk](https://alphacephei.com/vosk/) offline speech recognition
- [labelme](https://github.com/wkentaro/labelme)

---

Maintained by **Tathagata Saha**, independent AI researcher. [Website](https://personal-website-omega-nine-33.vercel.app) · [GitHub](https://github.com/Warlord437)
