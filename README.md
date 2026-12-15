# RoadSense

RoadSense detects stop, yield, speed limit, no entry and pedestrian crossing signs. It tracks a lead vehicle by image position. The Raspberry Pi 3 uses an RGB webcam and runs YOLOv8n with NCNN. The laptop also uses DeepLabV3+ for vehicle segmentation.

## Run locally

Install Git and Docker with Compose. The repository includes the trained models and sample videos.

```sh
git clone https://github.com/srijan2419/RoadSense-Pi.git
cd RoadSense-Pi
docker compose up --build
```

Open [Streamlit](http://127.0.0.1:8514), select **Five signs**, choose **Laptop CPU** and open **Scene 1**. A STOP box should appear. Press Ctrl+C and run `docker compose down` to stop.

## Raspberry Pi and tests

Use the [Windows and Pi setup](docs/SETUP.md) for the USB camera. The Docker demo runs on the host CPU. See [training, tests and sources](docs/EXPERIMENTS.md) to reproduce the experiments.

## Project files

- [Toronto video](data/toronto-five.mp4) and [file vs. webcam measurements](docs/results/toronto-comparison/). The first minute shows normal driving. The last 30 seconds show slowed close-ups.
- [Notebook](CaseStudy2_Traffic_Signs_Signals.ipynb), [test records](docs/results/) and [model checksums](docs/full-demo.sha256)
- [Proposal](docs/RoadSense-proposal.pdf), [report](docs/RoadSense-report.pdf) and [slides](docs/RoadSense-presentation.pptx)

OpenAI Codex assisted with code, data preparation, testing, debugging and documentation. See the [report, page 8](docs/RoadSense-report.pdf#page=8).
