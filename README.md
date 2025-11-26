# ARGUS-DASHBOARDs │ Unified Telemetry Suite

*"Situational awareness is the precursor to sovereign agency."*

---

## 👁️ Project Scope

ARGUS-DASHBOARD is a modular, high-fidelity observability suite designed to aggregate, correlate, and visualize real-time telemetry from heterogeneous systems.

Unlike traditional CRUD admin panels, ARGUS functions as a Real-Time Heads-Up Display (HUD). It prioritizes low-latency data rendering and high information density, serving as the central "Mission Control" for monitoring distributed mesh networks, biological signal streams, and algorithmic market operations.

**Core Philosophy**

- **Data Fusion:** Unifies disparate data types (Topology, Time-Series, Geospatial) into a single coherent interface.  
- **Low Latency:** Built on a WebSocket-first architecture to mirror system states with minimal delay.  
- **Data-Ink Ratio:** Adheres to Edward Tufte’s principles of minimizing non-data pixels. No decorative charts; strictly functional telemetry.  

---

## 📡 Core Modules

The dashboard is composed of specialized widgets designed to interface with specific infrastructure layers:

### 1. Grid Topology (Network Layer)

- **Visualizer:** 3D Force-Directed Graph using Three.js  
- **Data Source:** Consumes topology data from distributed consensus algorithms (e.g., indra-lattice)  
- **Function:** Visualizes node health, partition events, and message propagation paths across the mesh  

### 2. Bio-Telemetry (Wetware Layer)

- **Visualizer:** High-frequency canvas rendering (Canvas API / WebGL)  
- **Data Source:** Consumes streams from wetware-stream (EEG/ECG/GSR)  
- **Function:** Displays raw waveforms, FFT (Fast Fourier Transform) heatmaps, and derived focus/stress metrics in real-time  

### 3. Market Depth (Financial Layer)

- **Visualizer:** High-precision Candlestick charts and Heatmaps  
- **Data Source:** Interfaces with quantitative engines (e.g., cross-quant-vector)  
- **Function:** Visualizes order book depth, algorithmic execution triggers, and risk exposure vectors  

### 4. System Health (Watchdog Layer)

- **Visualizer:** Sparklines and Status Indicators  
- **Data Source:** Polling from kronos-rt daemons  
- **Function:** Monitors CPU jitter, thermal throttling, and "Dead Man's Switch" timers across physical nodes  

---

## 🏗️ Architecture & Stack

The system utilizes a modern, performance-oriented stack to ensure that the visualization layer does not become a bottleneck:

- **Frontend Framework:** React + TypeScript + Vite (for rapid HMR)  
- **Desktop Wrapper:** Tauri (Rust). Packages the web app as a secure native desktop binary with access to local system resources (Serial/IPC)  
- **State Management:** Zustand, selected for its transient-update performance (avoiding React Context re-render thrashing)  
- **Transport:** Secure WebSockets (wss://) and MQTT over WebSockets  

---

## 🚀 Getting Started

**Prerequisites**

- Node.js (v18+)  
- Rust (for Tauri native builds)  
- Access to local data streams (or use Demo Mode)  

**Installation**

Clone the repository:

```bash
git clone https://github.com/073145/argus-dashboard.git
cd argus-dashboard
```

Install dependencies:

```bash
npm install
```

Run in Demo Mode (Public Showcase): 
Starts the dashboard with synthetic data generators, allowing UI validation without backend connection:

```bash
npm run dev -- --mode=demo
```

Run in Production Mode:
Requires .env configuration pointing to live local services:

```bash
npm run tauri dev
```

---

## 🔒 Security: The "Open Shell" Strategy

This repository contains the Interface Layer only.

* Code Transparency: The visualization logic, React components, and rendering engines are Open Source (MIT).

* Operational Security: The dashboard is functionally inert without valid connection strings to upstream proprietary engines (e.g., Cognitive Models, Prediction Engines, Real-Time Executives). These credentials and endpoints must be provided via local, git-ignored .env files.

* Air-Gap Capable: Designed to function without public internet access, resolving all assets locally to ensure operation in secure, off-grid environments.

---

## ⚖️ License

### MIT License

Permission is hereby granted to use, copy, modify, and distribute this software for any purpose, recognizing that the specific data connectors may require proprietary upstream systems to function.
