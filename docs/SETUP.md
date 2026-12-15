# Raspberry Pi setup

Run the commands from the repository root. This setup uses Windows, Python 3.12, OpenSSH, FFmpeg and a Raspberry Pi 3 Model B running 32-bit Bookworm with Python 3.11. Stop any other RoadSense instance before starting.

## Laptop

```powershell
py -3.12 -m venv .venv
$py = ".\.venv\Scripts\python.exe"
& $py -m pip install -r requirements-training.txt
```

For the optional NVIDIA training setup, install the CUDA build before the requirements.

```powershell
& $py -m pip install --index-url https://download.pytorch.org/whl/cu121 torch==2.5.0 torchvision==0.20.0
```

## Connect the camera and Pi

Connect the USB webcam and put both machines on the same network. Run these commands on the Pi.

```sh
sudo apt update
sudo apt install -y python3-pip python3-numpy python3-pil ffmpeg
sudo systemctl start ssh
ls -l /dev/video0
whoami
hostname -I
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

On Windows, run `Connect-RoadSense.cmd`. Enter the username and Wi-Fi address printed above. Compare the host fingerprint with the Pi screen before accepting it. Enter the Pi password at the OpenSSH prompt. Wait for **CONNECTED**. The helper saves a dedicated key in your Windows SSH directory. Keep the private key off GitHub.

## Install the models

On Windows, run these commands in the same PowerShell session. They install the NCNN runtime and check the exported weights on the Pi.

```powershell
& $py tools/deploy_pi.py models/pi --reuse --prepare
& $py tools/install_signs.py models/detector
.\Run-RoadSense.cmd
```

Open [Streamlit](http://127.0.0.1:8514). In **Five signs**, choose **Pi 3 CPU** and **Scene 1**. In **B Live camera**, select **USB webcam**, **Pi 3 CPU** and **Start camera**. Use **Stop camera** before changing inputs.

For a screen test, play [the Toronto clip](../data/toronto-five.mp4) on the laptop facing the webcam. The dashboard's drive replay uses a different recording. The Pi processes the latest available frame and writes timing and detection rows to `output/sessions/` on the laptop.

The [FastAPI docs](http://127.0.0.1:8114/docs) and [health check](http://127.0.0.1:8114/health) run locally. POST requests require `X-RoadSense: 1`. Run `Stop-RoadSense.cmd` to close both services.

If the Pi address changes, repeat the connection step. For a model mismatch, redeploy both exports from the same checkout. See the [export record](model-exports.json) for the hashes used in earlier runs.
