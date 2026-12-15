# Training and tests

Use the [Windows environment](SETUP.md) and run these commands from the project root. The trained models are included. Retraining writes to the model and output folders, so use a separate clone for new runs.

## Model and data

The core classes are STOP, YIELD, SPEED LIMIT and NO ENTRY. The proposal's fifth class is PEDESTRIAN CROSSING. SPEED LIMIT groups numeric values. The USB camera supplies RGB only. No range, closing speed or time to collision is inferred. This is a supervised classroom prototype.

YOLOv8n supplies the five sign classes plus a grouped car, bus and truck class. The laptop also runs the original DeepLabV3+ notebook model to add vehicle regions. Only the supervised detector can supply a sign name. Confidence is the detector score. Each stream matches same-class boxes by overlap, confirms new tracks after two observations unless their first score reaches 0.64, and retains missed tracks for three frames. A central forward region selects at most one lead vehicle. The CSV records all visible tracked vehicles and the lead flag. The lead label describes image position and carries no claim about physical distance.

| Component | Configuration |
| --- | --- |
| Edge | Raspberry Pi 3 Model B Rev 1.2, 32-bit Raspbian Bookworm, 920 MiB visible RAM, Python 3.11.2 and NCNN 1.0.20260526. EMEET SmartCam Nova 4K at `/dev/video0`. |
| Training | Laptop RTX 4090, PyTorch 2.5.0+cu121, CUDA torchvision 0.20.0, Ultralytics 8.3.135. Fine-tune YOLOv8n and YOLO11n for 18 epochs each at 448 pixels. The proposal baseline YOLOv8n is the deployed model. |
| Detector | PNNX export with FP16 weight storage, four ARM threads and three output scales. Decode the six classes and distance distributions in shared code. Suppress overlapping boxes. Check sampled PyTorch logits on the Pi at four input sizes before deployment. |
| Segmentation | The unchanged notebook supplies the DeepLabV3+ architecture and training functions. A six-epoch run uses an ImageNet ResNet-34 encoder, weighted cross entropy plus Dice loss, mixed precision and one frozen encoder epoch. The original BDD100K split has 7,000 training, 500 validation and 500 reserved test images. |
| Interface | Streamlit connects to [FastAPI](http://127.0.0.1:8114/docs) on loopback. POST requests require the `X-RoadSense` header set to 1. SSH transports camera data and Pi commands. The Pi exposes no additional service port. |

**Privacy and recovery.** The app stores time-stamped event rows in `output/sessions/`. It does not save live webcam images. Idle sessions release their camera. A capture process stops after at most 905 seconds and can be restarted. For a busy camera, close earlier sessions. For SSH errors, check power, Wi-Fi and [Pi setup](SETUP.md). A different checkpoint hash requires redeployment.

## Datasets

The detector uses nine training shards from Mapillary and separate shards for validation and test. Original MTSD annotations identify categories by the image key and box coordinates because the mirror's standalone label dictionary uses a different ordering. [The mapping](results/sign_training/mapping.json) records evidence for each verified ID. Unmapped categories are ignored. The [scene manifest](results/sign_training/records.json) records source images and hashes. The build rejects duplicate Mapillary photo hashes. Source imagery does not establish disjoint driving sessions where sequence IDs are unavailable.

The training set contains 2,383 cropped Mapillary scenes and 750 BDD100K backgrounds. In 550 training backgrounds, two real GTSRB or LISA sign crops augment each scene. COCO predictions provide auxiliary vehicle labels for Mapillary training photos. BDD100K segmentation supplies approximate vehicle boxes on its backgrounds. The 316 validation photos and 313 scored test photos contain no pasted signs. Five demonstration photos come from a third shard. The driving clip is separate from all model training. The named-sign evaluation excludes the vehicle class. The grouped vehicle labels have no independent vehicle AP measurement.

- [Five-sign results on the Pi](results/sign_tests/pi320/detection.csv), [YOLOv8n on CUDA](results/sign_tests/v8_960/detection.csv), [YOLO11n on CUDA](results/sign_tests/v11_960/detection.csv), [tiled YOLOv8n on CUDA](results/sign_tests/v8_tiles/detection.csv). Each directory also contains the confusion matrix, raw detections, size and luminance subsets, and settings. The subset split uses image brightness as a proxy and does not establish recording time.
- The German Traffic Sign Detection Benchmark supplies a separate 900-scene experiment. Its 560 relevant boxes use IDs 14 for STOP, 13 for YIELD, 0–5 and 7–8 for SPEED LIMIT, 17 for NO ENTRY and 27 for PEDESTRIAN CROSSING. The scorer uses the archive's annotations, including only three pedestrian crossing boxes. All 900 photos are evaluated on the laptop using the exported YOLOv8n at [416 × 416](results/sign_tests/gtsdb416/detection.csv), [640 × 640](results/sign_tests/gtsdb640/detection.csv) and [overlapping tiles](results/sign_tests/gtsdb_tiles/detection.csv). The primary 313-image Mapillary set remains separate. A tiled run combines a 960 × 576 frame with 640 × 640 network inputs from overlapping crops.
- [Notebook training history](results/training/history.json), [test pixel counts](results/test_pixels.json), [component counts](results/object_results.json) and [sign detector training](results/sign_training/). These are separate tasks.
- [Hardware checks](results/checks.json), [browser checks](results/ui-checks.json), [unit checks](results/unit-tests.txt), [NCNN checks](results/detector_deploy.json), [track log](results/detections.csv) and [timing](results/frames.csv).

## Reproduce the experiments

Use a clean workspace and fresh cache for a new experiment. Keep the release weights unchanged. The trainer checks the notebook and archive hashes. The supplied notebook's original output cells refer to another run. The new scripts reuse the reviewed model and loss cells and adapt archive reading and prefetching for Windows. Use `--resume` for the notebook trainer after interruption.

```powershell
$cache = "$env:LOCALAPPDATA\RoadSense"
$d = "$cache\signs"
$run = "$cache\run01"
$archive = "$cache\bdd100k_seg_2018.zip"
New-Item -ItemType Directory -Force models,output | Out-Null
& $py tools/fetch.py --training
& $py tools/train.py $archive $run
Copy-Item "$run\scene_deeplabv3plus.pt" models
Copy-Item "$run\scene_meta.json" .
& $py tools/measure.py $archive $run
& $py tools/fetch_signs.py --train 9 --val 2
& $py tools/map_signs.py
& $py tools/sign_data.py
& $py tools/fetch_signs.py --train 9 --val 3
& $py tools/demo_photos.py 4 4 0 0 3
& $py tools/train_signs.py --teacher --name rs8 --epochs 18
& $py tools/train_signs.py --model yolo11n --name rs11 --epochs 18
& $py tools/export_signs.py "$d\runs\rs8\weights\best.pt" "$d\export-final"
& $py tools/deploy_pi.py "$cache\edge-build-final" --prepare
& $py tools/install_signs.py "$d\export-final"
& $py render.py
& $py tools/record_pi.py
& $py pi/score_signs.py "$d\scenes" output/sign_tests/v8_960 --width 960 --weights "$d\runs\rs8\weights\best.pt"
& $py pi/score_signs.py "$d\scenes" output/sign_tests/v11_960 --width 960 --weights "$d\runs\rs11\weights\best.pt"
& $py pi/score_signs.py "$d\scenes" output/sign_tests/v8_tiles --width 960 --weights "$d\runs\rs8\weights\best.pt" --tiles
& $py tools/gtsdb.py
& $py tools/pi_examples.py
```

For the native test, transfer `scenes/images/test` and `scenes/labels/test` to the matching directories in `~/roadsense/eval`. From the Pi demo directory run `PYTHONPATH=../bench/runtime OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=4 python3 score_signs.py ../eval ../eval/pi320`. Hold the operating confidence at 0.36 and match at IoU 0.50. The AP sweep starts at confidence 0.001 and uses 101-point interpolation from IoU 0.50 through 0.95.

## Test plan

Run the first command for offline unit tests. The remaining commands use the running Windows app, Microsoft Edge and the paired Pi. Leave the camera free. Set `$py = ".\.venv\Scripts\python.exe"` first.

```powershell
& $py -B -m pytest tests -q -p no:cacheprovider
& $py -B tools/verify.py --pi --out output/checks.json
& $py -B tools/verify_ui.py
```

| Test | Expected behavior |
| --- | --- |
| Unit | Decode the right class, preserve RGB and padding, select one forward vehicle, expire old tracks. |
| Functional | Five separate road photos return the expected named signs with bounded scores. A JPEG upload yields an overlay. |
| System | Start the paired services and run USB and video on the Pi. Verify camera release. |
| Integration | Exercise Streamlit, FastAPI, SSH, NCNN and model identity. |
| Error handling | Reject malformed or oversized images, invalid times, stale sessions and a busy camera. |
| Regression | Compare exported samples and repeated overlay digests. |
| Performance | Log processing time, request latency, frame sequence and warm FPS for each mode. |
| Bounded load | Complete 16 requests at concurrency four and continue to process frames. |

## Docker test

With Docker running, use `docker compose -p roadsense build` and `python tools/verify_container.py`. The test starts an isolated CPU container and checks Streamlit, FastAPI and all five examples. [Recorded test](results/container-check.json)

## Sources

- [Toronto video and sign timestamps](results/toronto-comparison/) from York University PIE, set 04, video 0004. [License](results/toronto-comparison/LICENSE-PIE.txt)

This release is for classroom study. Third-party materials retain their own terms. The sign crops and overlays adapt the Mapillary Traffic Sign Dataset for this educational demonstration. See its linked dataset notice, the [Pexels license](https://www.pexels.com/license/) for the driving clip and the [Ultralytics license](https://github.com/ultralytics/ultralytics/blob/main/LICENSE) for the detector framework.

- The team's proposal, course brief and [original notebook](../CaseStudy2_Traffic_Signs_Signals.ipynb).
- [Mapillary Traffic Sign Dataset images](https://huggingface.co/datasets/ThankGod/mapillary_traffic_sign_dataset) and [original annotation mirror](https://huggingface.co/datasets/NgTMDuc/cl_dataset/tree/main/MTSD/annotations). The demo uses five cropped and resized photographs for educational use. [Source identifiers](results/demo-sources.json) and [dataset notice](https://huggingface.co/datasets/NgTMDuc/cl_dataset/blob/main/MTSD/annotations/LICENSE.txt).
- S. Houben et al. (2013), [German Traffic Sign Detection Benchmark](https://sid.erda.dk/public/archives/ff17dc924eba88d5d01a807357d6614c/published-archive.html). The full-scene overlays preserve the original image extents.
- [GTSRB](https://benchmark.ini.rub.de/gtsrb_dataset.html), [GTSRB mirror](https://huggingface.co/datasets/bazyl/GTSRB), [LISA-C](https://www.kaggle.com/datasets/mmontiel/lisac-traffic-sign-classification-dataset) and [BDD100K](https://huggingface.co/datasets/dronefreak/BDD100K-Semantic-Segmentation).
- [Ultralytics release weights](https://github.com/ultralytics/assets/releases/tag/v8.3.0). [Daytime driving video by German Korb on Pexels](https://www.pexels.com/video/dash-cam-footage-in-city-driving-4644521/).
