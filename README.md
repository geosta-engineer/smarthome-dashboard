# 🏠 SmartHome Dashboard

> 🔒 **Source code is private.** This repository is a project showcase only. For inquiries, visit [my portfolio](https://geosta-engineer.github.io/gs-portfolio/) or contact giorgos.stavaras@gmail.com

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?style=flat-square&logo=express&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-5.0-660066?style=flat-square&logo=eclipse-mosquitto&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-4.x-FF6384?style=flat-square&logo=chart.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-6-47A248?style=flat-square&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=flat-square&logo=json-web-tokens&logoColor=white)

## Overview

A full-stack IoT dashboard that aggregates live sensor data from multiple home automation devices over MQTT and presents it through an interactive React interface. The backend exposes a REST API secured with JWT authentication, while real-time data streams are bridged to the browser via WebSockets. MongoDB stores historical readings and device configuration, enabling trend analysis with Chart.js visualizations.

## Tech Stack

- **React 18** — component-based frontend with hooks and context
- **Node.js 18 / Express 4** — REST API and WebSocket bridge server
- **MQTT 5.0 (Mosquitto)** — IoT messaging protocol for sensor data ingestion
- **Chart.js 4** — real-time and historical data charting
- **MongoDB 6** — time-series sensor data and device registry storage
- **JWT** — stateless authentication for API and dashboard access

## Key Features

- Live sensor data visualization (temperature, humidity, energy, motion)
- MQTT WebSocket integration for sub-second device updates
- JWT-based authentication with refresh token rotation
- REST API for device management and historical data queries
- Real-time device control (lights, thermostat, switches)
- Configurable alert thresholds with browser notifications

## Architecture

```
IoT Devices (MQTT Publish)
        │
        ▼
┌──────────────────┐
│  Mosquitto Broker│
└────────┬─────────┘
         │ MQTT Subscribe
         ▼
┌──────────────────────────────────────┐
│          Node.js / Express           │
│  ┌─────────────┐  ┌───────────────┐  │
│  │ MQTT Client │  │  REST API     │  │
│  │  (mqtt.js)  │  │  /api/v1/*    │  │
│  └──────┬──────┘  └──────┬────────┘  │
│         └────────┬───────┘           │
│              WebSocket               │
│          (ws broadcast)              │
└──────────────────┬───────────────────┘
                   │ HTTPS / WS
                   ▼
         ┌──────────────────┐
         │   React 18 SPA   │
         │  Chart.js panels │
         │  Device controls │
         └──────────────────┘
                   │
                   ▼
             MongoDB 6
          (sensor timeseries)
```

## 📬 Contact

Built by [Giorgos Stavaras](https://geosta-engineer.github.io/gs-portfolio/)
