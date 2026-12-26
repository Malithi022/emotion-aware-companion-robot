# Emotion-Aware Companion Robot with Human-in-the-Loop FER & Multimodal LLM Dialogue

A stationary, low-cost companion robot designed to mitigate academic stress through real-time facial expression recognition, speech-driven emotion verification, and context-aware conversational feedback. 

Built on a **distributed Raspberry Pi 4 + PC server architecture**, the system decouples real-world sensor/actuator I/O from heavy neural inference pipelines (DeepFace, Faster-Whisper, and GPT-4o-mini).

![Robot Physical Appearance](robot_front_view.png)

---

## 💡 Key Architectural Insights

1. **Human-in-the-Loop Emotion Confirmation:** Standard FER models underperform under unconstrained lighting and variable poses. Instead of responding directly to raw vision classifications, the robot asks for verbal confirmation (e.g., *"I think you are feeling sad. Am I correct?"*), enabling the user to confirm or correct their emotional state before shaping the conversation.
2. **Distributed Pi/PC Split Architecture:** Heavy AI inference is offloaded over local HTTP APIs to a host PC, allowing responsive performance without requiring dedicated hardware accelerators on the robot.
3. **Trimodal Affective Output:** Combines synthetic voice, dynamic animated LCD eyes across two SPI displays, and haptic vibration feedback in real time.

---

## 🛠 System Hardware & Pinout

![Hardware Block Diagram](robot_dual_eyes.png)

### Hardware Components
* **Embedded Controller:** Raspberry Pi 4 Model B (4GB / 8GB)
* **Camera Module:** Raspberry Pi Camera Module v1.3 (Sony OV5647, CSI ribbon)
* **Microphone:** INMP441 MEMS Digital Microphone (I2S interface)
* **Eye Displays:** 2× ST7735 1.44" $128 \times 128$ SPI TFT LCDs
* **Haptic Actuator:** Eccentric Rotating Mass (ERM) Vibration Motor Module
* **Audio Playback:** PAM8403 3W Stereo Amplifier + Miniature Speaker via 3.5mm TRRS jack
* **Chassis:** Custom 3D-printed enclosure with dedicated mounting and ventilation slots

### Raspberry Pi 4 Hardware Pinout

| Peripheral | Signal | BCM / GPIO | Physical Pin | Notes / Workarounds |
| :--- | :--- | :--- | :--- | :--- |
| **LCD 1 (Left Eye)** | MOSI / SCLK | GPIO 10 / 11 | Pins 19 / 23 | Shared SPI data & clock bus |
| | CS / DC / RST | GPIO 8 / 24 / 25 | Pins 24 / 18 / 22 | Dedicated chip select & reset lines |
| **LCD 2 (Right Eye)** | MOSI / SCLK | GPIO 10 / 11 | Pins 19 / 23 | Shared SPI data & clock bus |
| | CS / DC / RST | GPIO 7 / 23 / 27 | Pins 26 / 16 / 13 | Dedicated chip select & reset lines |
| **INMP441 Mic** | BCLK / WS / SD | GPIO 18 / 19 / 20 | Pins 12 / 35 / 38 | I2S mono mode (L/R tied to GND) |
| **ERM Vibration** | PWM / Digital IN | GPIO 26 | Pin 37 | Driven via daemon thread |
| **PAM8403 Amp** | Audio Output | Analog Audio | 3.5mm TRRS | Requires 4-pole TRRS adapter |

> **Critical Hardware Fixes Implemented:**
> * **Audio Output Grounding:** Standard 3-pole TRS audio cables short ground to composite video on the Pi 4. A 4-pole TRRS-to-TRS adapter resolves ground looping.
> * **I2S Overlay Conflict:** Standard `i2s-mmap` can lead to kernel panic on boot; replaced with `dtoverlay=googlevoicehat-soundcard` in `/boot/firmware/config.txt`.
> * **Display SPI Driver:** Built a custom `spidev` + `RPi.GPIO` frame-streamer to manage independent Chip Select lines without library locking conflicts.
> * **Mic Pre-amplification:** Raw INMP441 I2S samples record at ~4% full scale; handled via software gain staging (`sox gain 20`).

---

## 🧠 Software Architecture & Workflow

![Software Architecture & Workflow](system_architecture_flow.png)

## Code Snippet

### 1. Presence & Emotion Recognition Pipeline
* **Presence Polling:** Evaluates camera frames at 2-second intervals using DeepFace face-confidence scoring ($>0.5$ threshold triggers the session).
* **Multi-Frame Majority Voting:** Once a user is detected, captures 4 consecutive frames at 1-second intervals, discarding frames $<0.5$ confidence, and determines the dominant emotion class.
* **Voice-Driven Confirmation Loop:** Speaks the predicted emotion via `eSpeak`, records user speech for 5 seconds, and retains or updates the emotional state via keyword parsing before querying the LLM.

### 2. Conversational Generation (JSON Schema)
The PC Flask server constraints `GPT-4o-mini` to enforce coordinated multimodal feedback:
json
{
  "speech_text": "I hear how demanding the workload is. Remember to take small breaks.",
  "eye_animation": "sad_soft",
  "vibration_pattern": "slow_pulse"
}


* **Supported Expressions:** `neutral`, `happy`, `sad`, `sad_soft`, `angry`, `fear`, `surprised`, `disgust`, `calm`, `focused`, `blink`.
* **Supported Haptics:** `none`, `short_pulse` (3 rapid pulses), `slow_pulse` (rhythmic cat-purr bursts), `steady_light` (continuous micro-vibrations).

---

## 📊 Measured Performance & Benchmarks

The system was evaluated through functional integration tests and instrumented runtime benchmarks under real operating conditions:

| Metric | Measured Value | Notes & Analysis |
| :--- | :--- | :--- |
| **Speech-to-Text WER** | **4.7%** (Corpus) | Evaluated over 10 benchmark sentences (64 words); 8/10 without errors. |
| **FER Accuracy (FER2013)** | **40.0%** (Macro F1: 0.34) | Evaluated across 35 test images. High recall on `happy` (0.80), strong bias toward `neutral`. |
| **Server Turn Latency** | **4.27 s** (Mean) | Dominated by Whisper STT (2.23 s) and GPT-4o-mini (2.04 s). |
| **FER Frame Processing** | **0.86 s** | DeepFace inference on host PC CPU. Initial cold-start: 6.73 s. |
| **JSON Schema Compliance** | **29%** (1st try) / **100%** (Retry) | Automated conversational recovery mechanism prevented user-facing exceptions. |

![Confusion Matrix](confusion_matrix.png)

---

## 🚀 Installation & Getting Started

Both devices must be on the same local network.

### 1. PC server
```bash
git clone https://github.com/Malithi022/emotion-aware-companion-robot.git
cd emotion-aware-companion-robot/pc_server
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
export OPENAI_API_KEY="your-api-key"
python pc_server.py
```
The server listens on port 5000. Find the PC's IP address with `hostname -I` (Linux) or `ipconfig` (Windows).

### 2. Raspberry Pi 4 client
Add to `/boot/firmware/config.txt`, then reboot:
```ini
dtparam=spi=on
dtoverlay=googlevoicehat-soundcard
```
Install and run:
```bash
sudo apt-get update
sudo apt-get install -y git espeak sox libsox-fmt-all alsa-utils python3-picamera2 python3-venv
git clone https://github.com/Malithi022/emotion-aware-companion-robot.git
cd emotion-aware-companion-robot/pi_client
python3 -m venv --system-site-packages venv
source venv/bin/activate
pip install -r requirements.txt
nano pi_client.py   # set PC_SERVER to http://<PC IP>:5000
python pi_client.py
```
Run `arecord -l` to check the microphone's card number. If it is not 3, change `plughw:3,0` in `pi_client.py`.

### Privacy and security
The server has no authentication, so run it only on a network you trust. Conversations are saved to `pi_session_log.csv` on the PC. Speech is transcribed on the PC, and the conversation text is sent to OpenAI.

---

## 👤 Author & Academic Context

* **Author:** Malithi Elangasinha  
* **Degree:** B.Sc. (Hons) in Science and Technology (Mechatronics Specialization)  
* **Institution:** Department of Science and Technology, Faculty of Applied Sciences, Uva Wellassa University of Sri Lanka  
* **Supervisor:** Dr. A. R. P. C. C. J. Amarasinghe  
* **Co-Supervisor:** Ms. B. C. Liyanapathirana  
* **Contact:** melangasinha01@gmail.com

