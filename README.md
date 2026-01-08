# 📊 Server Monitoring Stack

A complete, containerized monitoring solution for Linux servers. Built with **Prometheus**, **Grafana**, and **Node Exporter**.

This project provides a "one-click" deployment to track system performance (CPU, RAM, Disk I/O, Network traffic) with historical data and visualization.

![Project Status](https://img.shields.io/badge/status-active-success)
![Docker](https://img.shields.io/badge/Docker-Enabled-blue)

## 🚀 Features

* **Real-time Monitoring:** Collects hardware metrics every 15 seconds.
* **Infrastructure as Code:** Fully defined in `docker-compose.yml`.
* **Data Persistence:** Metrics and dashboard settings are saved in Docker volumes.
* **Ready-to-use Dashboard:** Includes a pre-downloaded JSON template for Node Exporter.
* **Isolated Network:** Services communicate via an internal Docker bridge network.

## 🛠 Tech Stack

* **[Prometheus](https://prometheus.io/):** Time-series database & monitoring system.
* **[Node Exporter](https://github.com/prometheus/node_exporter):** Hardware and OS metrics exporter.
* **[Grafana](https://grafana.com/):** The open platform for analytics and monitoring.
* **Docker & Docker Compose:** Containerization and orchestration.

## 📂 Project Structure

```text
.
├── dashboards
│   └── node-exporter-full.json   # Pre-configured Grafana dashboard
├── prometheus
│   └── prometheus.yml            # Prometheus scrape config
├── docker-compose.yml            # Main stack definition
└── README.md

## ⚙️ Installation

### 1. Prerequisites
* **Docker** and **Docker Compose** installed on the server.
* Ports **3001** (Grafana) and **9090** (Prometheus) must be available (not used by other services).

### 2. Deployment
Clone the repository and start the stack:

```bash
git clone [https://github.com/YOUR_USERNAME/server-monitoring.git](https://github.com/YOUR_USERNAME/server-monitoring.git)
cd server-monitoring
docker compose up -d
```
### 3. Verification
Check if containers are running correctly:

```bash
docker compose ps
```

## 🔧 Configuration (First Run)

### 1. Access Grafana
Open your browser and go to:
`http://YOUR_SERVER_IP:3001`

* **Default login:** `admin`
* **Default password:** `admin` (you will be asked to change it)

### 2. Connect Data Source
1. Go to **Connections** -> **Data Sources** -> **Add new data source**.
2. Select **Prometheus**.
3. In the **Prometheus server URL** field, enter the internal Docker DNS name:
   ```text
   http://prometheus:9090
4. Scroll down and click Save & Test. You should see a green success message.

### 3. Import Dashboard
1. Go to **Dashboards** -> **New** -> **Import**.
2. Click **Upload dashboard JSON file**.
3. Select the `node-exporter-full.json` file located in the `dashboards/` folder of this repository.
4. Select your **Prometheus** data source and click **Import**.
