# IoT Class 2025 - System Components

This project consists of several services working together for **real-time IoT data processing, prediction, and visualization**.

---

## Components

- **`iot-class-2025-data-to-influxdb`**
  - Streams **sensor data** into **InfluxDB**.
  - Enables **time-series storage** for efficient querying.
  - Provides data backend for **Grafana dashboards** (visualization).

- **`iot-class-2025-mqtt-bridge-kafka`**
  - Bridges messages from **MQTT** (commonly used for IoT devices) into **Kafka**.
  - Ensures reliable, scalable ingestion of sensor events.
  - Kafka allows buffering, scaling, and replay of IoT data streams.

- **`iot-class-2025-online-ml-predict`**
  - Performs **online machine learning** with **real-time training**.
  - Consumes sensor data from **Kafka**.
  - Runs predictions on incoming data streams.
  - Writes both:
    - **Predicted values**
    - **Model metrics** (for monitoring accuracy and performance).
  - Supports continuous model improvement as new data arrives.

- **`iot-class-2025-publisher`**
  - Simulates **sensor data streaming**.
  - Publishes data to **MQTT broker**.
  - Useful for testing the whole pipeline without physical IoT devices.

---

## Workflow Overview

1. **Publisher** → sends synthetic IoT sensor data → **MQTT**  
2. **MQTT Bridge** → forwards messages → **Kafka**  
3. **Online ML** → consumes Kafka data → trains & predicts → writes results  
4. **Data-to-InfluxDB** → stores time-series data → **Grafana** visualizes  
