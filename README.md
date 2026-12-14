# 🧱 SAPPER-AI: Computer Vision for Field Material & Equipment Awareness

**Course:** CS595: Applied Machine Learning | Stevens Institute of Technology  
**Author:** Wayne Cook (Group 22)  
**Instructor:** Dr. Tao Han  
**Local Link:** https://b8d3b5f8f8fc01e2c4.gradio.live/
---

## 📌 Project Overview

**SAPPER-AI** is an applied computer vision project designed to automate physical material counting and equipment tracking for civil engineering, military logistics, and emergency disaster response.

Having experienced the headache of hand-counting inventory under extreme sleep deprivation during field deployments across the US, Europe, and the Middle East, I built SAPPER-AI to replace manual tally sheets with a fast, reliable machine learning workflow.

Instead of relying on unmonitored automation, SAPPER-AI operates on a **Point, Count, Verify** methodology:
1. **Capture**: Take or upload a site photograph via mobile device or web browser.
2. **Review**: Fine-tuned **Ultralytics YOLO (v8/YOLO11)** detects items, draws color-coded bounding boxes, and displays predicted class counts.
3. **Verify**: The human operator inspects the results, adjusts counts using interactive numerical override fields, and generates an verified resource tracking log.

---

## 🚀 Key Features

* **Multi-Class Object Detection**: Trained across 10 essential field classes:
  * *Structural Materials*: `Stack`, `Wooden-Pallet`, `sand_bag`
  * *Heavy Machinery*: `bulldozer`, `dump truck`, `excavator`
  * *Field Tools & Personnel*: `hammer`, `ratchet`, `wrench`, `worker`
* **Human-in-the-Loop UX**: Editable numerical inputs allow operators to easily correct miscounts caused by lighting, heavy clutter, or stacking angles.
* **Engineering Resource Logistics Engine**: Automatically converts verified item counts into actionable metrics (payload tonnage, pallet requirements, and storage footprints).
* **Pre-Deployment In-Situ Training Extension**: Designed so operational units facing workplace data classification constraints (OPSEC) can fine-tune weights locally on site-specific gear photos prior to field deployment.
* **Cloud-Native Deployment**: Packaged in a Docker container and deployed via Google Cloud Run for serverless access.

---

## 🛠️ System Architecture & Tech Stack

[ Roboflow Dataset ] ──> [ Google Colab T4 GPU ] ──> [ Fine-Tuned YOLO11 (best.pt) ] │ ▼ [ Google Cloud Run ] <── [ Docker Container ] <── [ Gradio Web UI (app.py) ]
* **ML Baseline**: Ultralytics YOLOv8 / YOLO11 (3.01M parameters)
* **Dataset Management**: Roboflow (`waynes-workspace-4ukoz`)
* **Compute Environment**: Google Colab (NVIDIA T4 GPU)
* **Web App Framework**: Gradio
* **Containerization & Hosting**: Docker, Google Cloud Run

---

## 📂 Repository Structure

```text
├── README.md                     # Project documentation
├── Sapper-AI(In-Progress).ipynb  # Primary Google Colab notebook (Data ingestion, YOLO fine-tuning, UI testing)
├── app.py                        # Gradio web application script with human verification & resource log
├── Dockerfile                    # Containerization build setup for Google Cloud Run
├── requirements.txt              # Python dependencies
└── models/
    └── best.pt                   # Exported fine-tuned PyTorch model weights (6.5 MB)
💻 Quickstart GuideOption 1: Running in Google Colab (Recommended)Open Sapper-AI(In-Progress).ipynb in Google Colab.Enable GPU hardware acceleration (Runtime > Change runtime type > T4 GPU).Run all cells to download the Roboflow dataset, train the YOLO model, and launch the live Gradio interface (share=True).Option 2: Local Setup# Clone the repository
git clone [suspicious link removed]
cd sapper-ai

# Install dependencies
pip install -r requirements.txt

# Run the Gradio application
python app.py
📊 Performance & ValidationEpoch CheckpointTraining Hardware$\text{mAP}_{50}$$\text{mAP}_{50-95}$Precision ($P$)Recall ($R$)Zero-Shot Baseline (yolov8n.pt)Intel Xeon CPU1.47%0.75%1.5%15.2%10-Epoch Fine-TuningIntel Xeon CPU49.0%34.1%79.7%34.0%50-Epoch Extended TrainingNVIDIA T4 GPU56.2%38.9%83.2%41.5%🤖 AI Development Tools DisclosureIn accordance with CS595 course guidelines, AI coding tools (ChatGPT and GitHub Copilot) were utilized throughout this project for prototyping Gradio event handlers, debugging Docker OpenCV system dependencies, and refining technical documentation.📜 License & AcknowledgmentsDeveloped for CS595 Applied Machine Learning at Stevens Institute of Technology.
Special thanks to Dr. Tao Han, the Ultralytics team, and Roboflow for providing open-access tooling.
