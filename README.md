# dice-roll-detector

Automatic detection of dice rolls in video with Python and OpenCV: it finds the moment the five dice stop moving, reads the value of each die and produces an annotated video with bounding boxes and the total of the roll, using only classic image processing.

<div align="center">
  <img src="images/dice_roll_1_result.jpg" alt="Detected dice roll" width="35%">
</div>

## How it works

The input videos show five red dice thrown onto a green table.

1. **Frame loading**: every frame of the video is read and converted to RGB.
2. **Table segmentation**: the green table is segmented in HSV space, and its inverse mask leaves the dice (and anything else on top of the table).
3. **Dice filtering**: connected components are filtered by area and, if needed, by aspect ratio, so that only die-shaped blobs remain.
4. **Static dice detection**: a frame is a candidate when it has 5 or 6 dice-sized components and enough visible green pixels (no hand covering the table). The similarity between the dice masks of consecutive frames identifies the moment the dice stop moving, until they are picked up again.
5. **Reading the dice**: on a reference frame in the middle of the static interval, each die is cropped, blurred and thresholded, and its pips are counted with connected components.
6. **Annotated video**: a blue bounding box and the die value are drawn on every frame of the static interval, together with the total of the roll, and the result is saved as a new video.

Results on the sample videos:

| Video | Dice values | Total |
| --- | --- | --- |
| `dice_roll_1.mp4` | 4, 1, 3, 1, 2 | 11 |
| `dice_roll_2.mp4` | 3, 2, 1, 3, 2 | 11 |
| `dice_roll_3.mp4` | 2, 2, 4, 2, 2 | 12 |
| `dice_roll_4.mp4` | 2, 3, 5, 2, 2 | 14 |

## Project structure

| Path | Description |
| --- | --- |
| `dice_roll_detector.py` | Main pipeline: detects when the dice stop, reads them and writes the annotated video. |
| `hsv_color_segmentation.py` | HSV color segmentation helpers and an interactive trackbar GUI used to tune the color thresholds. |
| `frame_viewer.py` | Interactive frame-by-frame video viewer (←/→ to move, ↑ to compare with the previous frame, Esc to quit). |
| `examples/` | Minimal examples for reading a video frame by frame and writing a video with OpenCV. |
| `input_videos/` | Sample videos `dice_roll_1.mp4` … `dice_roll_4.mp4` (1080×2224, 30 fps). |
| `output_videos/` | Annotated results (`dice_roll_<n>_detected.mp4`) and the output of the write example. |
| `frames/` | Frames extracted from one of the videos, used to inspect and tune the segmentation. |
| `images/` | README images. |
| `docs/problem-statement.pdf` | Original problem statement (in Spanish). |
| `docs/image-processing-report.pdf` | Full write-up: methodology, intermediate results and conclusions (in Spanish). |

## Getting started

### Requirements

- Python 3.8+
- NumPy, Matplotlib and OpenCV

### Installation

```bash
git clone https://github.com/<your-username>/dice-roll-detector.git
cd dice-roll-detector

python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

### Usage

Process a video (choose it with `n_tirada` near the bottom of the script, 1 to 4):

```bash
python dice_roll_detector.py
```

The script prints the video details and the frames where the dice stop and are picked up, plays the annotated video and saves it to `output_videos/dice_roll_<n>_detected.mp4`.

Helper tools:

```bash
python hsv_color_segmentation.py   # tune HSV thresholds interactively
python frame_viewer.py             # browse a video frame by frame
```

## Contributing

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-feature`.
3. Commit your changes: `git commit -m "Add my feature"`.
4. Push the branch: `git push origin feature/my-feature`.
5. Open a pull request.

## Authors

- Nancy Lucía Cima
- Gonzalo Longo
- Julia Sumiacher

## License

This project is licensed under the MIT License.
