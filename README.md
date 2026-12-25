<img width="100%" alt="Scrap detection on Azure: camera, IoT Hub, ResNet, Cosmos DB, Power BI." src="https://raw.githubusercontent.com/dupre1/dupre1/main/assets/cover-screws.svg">

# Scrap detection on Azure

**Finds faulty screws while they are being made, not after.** Built on Azure and designed for 1,000 screws a minute. The cost model is part of the work: on material savings alone it would need 25 percentage points less scrap to break even, so the case rests on avoided recalls.

> This repository holds the write-up. The function, the container app and the dashboard file are not included.

An end-to-end Azure cloud architecture for proactive, near-real-time scrap detection in high-volume screw manufacturing — combining computer vision, IoT telemetry, and a Power BI monitoring dashboard.

> Developed as part of the module **Big Data**  
> MSc Business Informatics · Hochschule für Wirtschaft und Gesellschaft Ludwigshafen am Rhein

---

## Table of Contents

- [About the Project](#about-the-project)
- [Big Data Characteristics (4 Vs)](#big-data-characteristics-4-vs)
- [Features](#features)
- [Tech Stack & Architecture](#tech-stack--architecture)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Data Production (Azure Function + IoT Hub)](#1-data-production-azure-function--iot-hub)
  - [2. Model & Evaluation (Container App)](#2-model--evaluation-container-app)
  - [3. Power BI Monitoring Dashboard](#3-power-bi-monitoring-dashboard)
- [Project Structure](#project-structure)
- [ML Model & Data Fusion Logic](#ml-model--data-fusion-logic)
- [Economic Evaluation](#economic-evaluation)
- [Monitoring Dashboard](#monitoring-dashboard)


---

## About the Project

**Scrap Detection** addresses a core challenge in high-volume manufacturing (HVM): conventional quality control is reactive. Defects are detected too late — after significant quantities of faulty parts have already been produced.

This project implements a **proactive, data-driven quality pipeline** for screw production. Each screw is assessed in near-real-time using two data modalities:

- 📷 **Visual inspection** – image classification via a PyTorch ResNet model (transfer learning on the [MVTec Anomaly Detection Dataset](https://www.kaggle.com/datasets/thtuan/mvtec-anomaly-detection-dataset))
- ⚖️ **Weight measurement** – simulated tolerance check (±0.2g around a 10g baseline)

Results are fused into a final quality decision (Class A / B / C), persisted in Cosmos DB, and visualized in a Power BI dashboard.

The system is designed to process up to **1,000 screws per minute** — the throughput of real industrial thread-rolling machines.

---

## Big Data Characteristics (4 Vs)

| Dimension | Details |
|-----------|---------|
| **Volume** | Up to 1 TB/day in image data · Petabyte-scale data lake requirement over a year |
| **Velocity** | 1,000 units/min → 60ms processing window per screw · Near-real-time end-to-end latency |
| **Variety** | Unstructured image data (PNG/JPEG) fused with structured JSON telemetry (weight, metadata) |
| **Veracity** | Dual-modal data fusion minimizes Type-II errors (false "Good" classification) |

---

## Features

- 🏭 **Production Simulation** – Azure Function mimics a screw production line, streaming batched JSON telemetry to IoT Hub
- 📷 **Image Classification** – ResNet-based PyTorch model classifies screw images as "good" or "bad" with confidence scores
- ⚖️ **Weight Tolerance Check** – Simulated sensor data with configurable tolerance window and dynamic fault probability
- 🔀 **Data Fusion** – Vision result + weight check combined into Quality Class A / B / C
- 💾 **Persistent Results** – All classifications stored per-screw in Azure Cosmos DB
- 📈 **Power BI Dashboard** – Three-view monitoring dashboard (Financial · Quality · Box Drill-Down)
- 🚨 **Early Warning System** – Alert triggered when the last 5 production boxes are all Class C
- ⚙️ **Auto-Scaling** – Container App scales 0–20 replicas based on CPU load

---

## Tech Stack & Architecture

| Component | Technology |
|-----------|------------|
| Data Production | Python 3.11, Azure Functions (Timer Trigger), Azure Blob Storage |
| Message Broker | Azure IoT Hub / Event Hub |
| Inference Service | FastAPI, PyTorch (ResNet), Azure Container App |
| Container Registry | Azure Container Registry |
| Database | Azure Cosmos DB (NoSQL, Serverless) |
| Monitoring | Power BI Desktop (DAX measures, What-if parameters) |
| Infrastructure | Azure Resource Group, Virtual Network, Key Vault |

### Pipeline Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│  DATENPRODUKTION          MODELL & EVALUIERUNG        MONITORING    │
│                                                                     │
│  ┌──────────┐  Random   ┌──────────┐  JSON    ┌───────────────┐    │
│  │  Azure   │──Image──► │  Azure   │─Msg ───► │  Container    │    │
│  │  Blob    │           │ Function │          │  App (FastAPI  │    │
│  │ Storage  │           │(Simulate)│          │  + ResNet)    │    │
│  └──────────┘           └────┬─────┘          └──────┬────────┘    │
│                              │                        │             │
│                         JSON + Blob URL         Classification +   │
│                              │                  Weight Fusion       │
│                              ▼                        │             │
│                        ┌──────────┐                   ▼             │
│                        │ IoT Hub  │            ┌──────────────┐    │
│                        └──────────┘            │  Cosmos DB   │    │
│                                                └──────┬───────┘    │
│                                                        │             │
│                                                        ▼             │
│                                               ┌──────────────┐     │
│                                               │  Power BI    │     │
│                                               │  Dashboard   │     │
│                                               └──────────────┘     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Getting Started

### Prerequisites

- Azure Account (Azure for Students works)
- Python 3.11
- Docker
- Azure CLI
- Azure Functions Core Tools
- VS Code with Azure Functions & Python extensions
- Power BI Desktop

---

### 1. Data Production (Azure Function + IoT Hub)

**Create Azure Resources:**

```bash
# Resource Group
az group create --name rg-screw-sim-dev --location germanywestcentral

# Storage Account + Container
az storage account create --name stscrewsdev --resource-group rg-screw-sim-dev \
  --location germanywestcentral --sku Standard_LRS
az storage container create --name screws-unprocessed \
  --account-name stscrewsdev --public-access off

# IoT Hub
az iot hub create --name iothub-screws-dev --resource-group rg-screw-sim-dev \
  --sku F1 --partition-count 2
```

**Set up local Azure Function project:**

```bash
mkdir screw-processor-func && cd screw-processor-func
py -3.11 -m venv .venv && .venv\Scripts\activate   # Windows
func init . --worker-runtime python
pip install azure-functions azure-storage-blob azure-iot-device
```

**Configure `local.settings.json`:**

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "<your-storage-connection-string>",
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "stscrewsdev_STORAGE": "<your-storage-connection-string>",
    "IOTHUB_DEVICE_CONNECTION_STRING": "HostName=...;DeviceId=...;SharedAccessKey=..."
  }
}
```

**Run locally:**

```bash
func start
```

**Deploy to Azure via VS Code:**  
Right-click on the project in the Azure Functions extension → *Deploy to Azure* → *Create new Function App* → `func-screw-processor` · Python 3.11 · Germany West Central

---

### 2. Model & Evaluation (Container App)

**Create Container Registry & Cosmos DB:**

```bash
az acr create --name screwregistry --resource-group rg-screw-sim-dev \
  --sku Basic --admin-enabled true

az cosmosdb create --name screwdb --resource-group rg-screw-sim-dev \
  --locations regionName=germanywestcentral --capabilities EnableServerless
```

**Build & push Docker image:**

```bash
az login
az acr login -n screwregistry
docker build -t screw-classifier .
docker tag screw-classifier screwregistry.azurecr.io/screw-classifier:1.0
docker push screwregistry.azurecr.io/screw-classifier:1.0
```

**Dockerfile (included in repo):**

```dockerfile
FROM python:3.11-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN apt-get update && apt-get install -y libgl1 \
    && pip install --no-cache-dir -r requirements.txt
COPY model ./model
COPY app.py .
EXPOSE 8080
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "1"]
```

**Required Container App environment variables:**

| Variable | Value |
|----------|-------|
| `MODEL_PATH` | `model/model.pth` |
| `LABELS_PATH` | `model/labels.json` |
| `COSMOS_URL` | Your Cosmos DB endpoint |
| `COSMOS_DB` | `screw-classifications` |
| `COSMOS_CONTAINER` | `predictions` |
| `EVENT_HUB_BATCH_SIZE` | `25` |
| `EVENT_HUB_MAX_CONCURRENCY` | `25` |
| `COSMOS_KEY` | Cosmos DB primary key |
| `EVENT_HUB_CONNECTION` | IoT Hub Event Hub-compatible endpoint |
| `BLOB_STORAGE_CONNECTION` | Storage account connection string |

**Auto-scaling rule:** Scale out at CPU > 60%, min 0 replicas, max 20 replicas.

---

### 3. Power BI Monitoring Dashboard

1. Open Power BI Desktop → *Get Data* → *Azure Cosmos DB V2*
2. Connect using your Cosmos DB endpoint and primary key
3. Load the `predictions` container
4. Create the calculated `Batch_Aggregation` table (DAX):

```dax
Batch_Aggregation = SUMMARIZE(
  predictions, predictions[batchId],
  "Avg_weight_batch", AVERAGE(predictions[weight_g]),
  "Avg_prediction_batch", AVERAGE(predictions[probability])
)
```

5. Set a 1:n relationship between `Batch_Aggregation[batchId]` and `predictions[batchId]`
6. Create measures for scrap rate, dynamic class thresholds, profit simulation, and early-warning alerts (see full guide in `Step-By-Step-Guide_BigData.pdf`)

---

## Project Structure

```
scrap-detection/
│
├── screw-processor-func/          # Azure Function (data production)
│   ├── function_app.py            # Timer trigger, image selection, IoT Hub sender
│   ├── host.json
│   ├── local.settings.json        # Local config (gitignored)
│   └── requirements.txt
│
├── container-app/                 # FastAPI inference service
│   ├── app.py                     # IoT Hub consumer, classification, Cosmos DB writer
│   ├── Dockerfile
│   ├── requirements.txt
│   └── model/
│       ├── model.pth              # Fine-tuned ResNet weights
│       └── labels.json            # Class label mapping
│
├── powerbi/
│   └── scrap_dashboard.pbix       # Power BI report file
│
└── README.md
```

---

## ML Model & Data Fusion Logic

The classification model uses **Transfer Learning on ResNet** (PyTorch), fine-tuned on the MVTec Anomaly Detection Dataset (screws subset):

- **Training set:** 320 images (1024×1024px, good screws only)
- **Test categories:** `good`, `manipulated_front`, `scratch_head`, `scratch_neck`, `thread_side`, `thread_top`

**Fusion decision logic:**

| Vision Result | Weight in Tolerance | Quality Class |
|---------------|---------------------|---------------|
| Good | ✅ Yes | **A** – Good |
| Mixed | ⚠️ Partial | **B** – Warning |
| Bad | ❌ No | **C** – Scrap |

**Fault probability simulation** (machine wear model):

```
Initial fault probability: 3%
Increments on each faulty part → up to 80% maximum
```

---

## Economic Evaluation

| Parameter | Value |
|-----------|-------|
| Annual production capacity | 2.5 billion units |
| Unit cost | €0.008 / screw |
| CAPEX (implementation) | €2,000 |
| OPEX (annual Azure costs) | ~€5,000,000 |
| Break-even scrap reduction needed | **25 percentage points** |

**Conclusion:** The architecture is not primarily justified by material cost savings alone. Its core value lies in **strategic risk mitigation** — preventing recall campaigns (e.g. Tesla Model S: 123,000 vehicles recalled over faulty bolts; Stellantis: 760,000 vehicles) whose costs dwarf the system's operating expenses by orders of magnitude.

---

## Monitoring Dashboard

Three dashboard pages in Power BI:

**Financial** – What-if simulation of batch quality thresholds and pricing, total profit, max potential profit

**Quality** – Scrap rate gauge with alerts, average model confidence, early-warning indicator for the last 5 boxes, full batch list

**Box** – Drill-down to individual box level: per-screw weight, model confidence, and quality prediction; highlights whether issues stem from material defects or model uncertainty

---


> 💡 *This project demonstrates how Big Data cloud architectures can shift quality control from reactive sampling to proactive, real-time detection — and how to quantify that shift in business terms.*
