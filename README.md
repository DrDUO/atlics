<div align="center">

# ATLICS
### Adaptive Traffic Light Control System — for Lagos State, Nigeria

*Queue-aware, edge-intelligent traffic signal control that turns fixed timers into decisions based on what is actually on the road.*

![ATLICS 3D reference framework](docs/images/01-3d-framework.png)

</div>

---

## 1. What is ATLICS?

**ATLICS** is a proposed **Adaptive Traffic Light Control System** designed for the road conditions of **Lagos State**. Instead of giving every approach the same green time regardless of demand ("time-sharing"), ATLICS **measures the queue on every approach in real time** and **allocates green time in proportion to demand** — for example, prioritising a 20-vehicle queue over a 5-vehicle queue.

It combines:

- **Computer Vision (CV) and IoT sensors** to detect vehicle queues in real time.
- **Edge computing** at each junction for immediate, low-latency local decisions.
- **Cloud integration** for city-wide synchronisation, analytics and machine-learning model updates.
- **Fallback mechanisms** so junctions stay safe and predictable during power or network failures.

> This repository contains the **documentation and design package only** (README + `docs/`). It does not contain source code.

## 2. The problem it solves

Fixed-time signals in Lagos allocate equal time to lanes regardless of vehicle count. The result:

| Symptom | Effect |
|---|---|
| No adaptation to actual queue lengths | Heavy lanes stay blocked while near-empty lanes get green |
| Lane starvation at peak hours | Unnecessary delay and driver frustration |
| Idle engines in long queues | Higher fuel use and emissions, lost productivity |

## 3. Unique features

| # | Feature | What makes it distinctive |
|---|---|---|
| 1 | **Real-time queue detection** | Cameras with CV (e.g. YOLO) count vehicles every 5–10 s and measure lane density, backed by loop sensors and GPS for redundancy |
| 2 | **Dynamic time allocation** | Green duration follows queue length while keeping the overall cycle balanced (no lane starvation) |
| 3 | **Machine-learning integration** | Queue prediction and anomaly detection (e.g. accidents) enable proactive control and emergency prioritisation |
| 4 | **Built for Lagos traffic** | Designed around danfo buses, okadas, BRT buses and trucks, and around power instability |
| 5 | **Fallback mechanisms** | Reverts to fixed-time control on power or connectivity loss to maintain reliability |
| 6 | **Edge + Cloud hybrid** | Junctions decide locally; the cloud coordinates the city |
| 7 | **Scalable and modular** | Start with one junction and grow city-wide using containerisation (e.g. Docker) |
| 8 | **Dashboards and manual override** | Web/mobile monitoring, logging, analytics and operator control |
| 9 | **Security and privacy** | Secure communication and privacy-focused video processing through data anonymisation |

Full analysis: [`docs/01-project-overview.md`](docs/01-project-overview.md)

## 4. Architecture

A modular, hybrid **IoT – Edge – Cloud** model that prioritises low-latency local control at intersections while enabling central cloud oversight.

![System architecture](docs/images/02-system-architecture.png)

Details, data flows and the fallback state machine: [`docs/02-architecture.md`](docs/02-architecture.md)

## 5. 3D framework design

The five-layer reference framework (Perception → Edge → Connectivity → Cloud → Application), with Security & Privacy and Power Resilience as cross-cutting concerns, is shown at the top of this page and explained in [`docs/03-3d-framework-design.md`](docs/03-3d-framework-design.md).

## 6. Lagos State case study — interface in 3D

Three interface screens show ATLICS working in a Lagos congestion scenario during the evening peak. Full walkthrough: [`docs/04-lagos-case-study.md`](docs/04-lagos-case-study.md)

### Screen 1 — Live junction digital twin (Ojuelegba)
CV detects danfo, okada, cars, BRT and trucks; the south approach (queue of 20) gets the longest green.

![Screen 1](docs/images/03-screenshot-1-live-junction.png)

### Screen 2 — Adaptive allocation vs fixed-time (Oshodi)
Green time shifts to the heaviest approach; the dashboard compares wait times, split and ML forecast.

![Screen 2](docs/images/04-screenshot-2-adaptive-allocation.png)

### Screen 3 — City-wide command centre (Mainland – Island – Lekki)
Incident detection, emergency green wave and a fallback-mode node during a grid outage.

![Screen 3](docs/images/05-screenshot-3-city-command-centre.png)

> **Note:** these are concept UI mock-ups with **illustrative data**. They are not field measurements and do not depict real signal installations.

## 7. Anticipated impact

- **Reduced congestion:** an estimated **20–40% reduction in average wait times**, based on global simulation models (not yet validated in Lagos).
- **Optimised flow:** a shift from "fixed cycles" to "queue-aware" algorithms that prevent lane starvation.
- **Economic and environmental gains:** lower fuel consumption, reduced carbon emissions and increased productivity for Lagos commuters.

## 8. Suggested roadmap

1. **Pilot:** one high-congestion junction, vision + edge controller, fallback validated.
2. **Corridor:** several linked junctions with cloud synchronisation and dashboards.
3. **District / city:** containerised roll-out, ML prediction, emergency-priority corridors.

## 9. Repository structure

```
.
├── README.md
└── docs/
    ├── 01-project-overview.md        # Descriptive analysis and unique features
    ├── 02-architecture.md            # Layers, modules, data flow, fallback logic
    ├── 03-3d-framework-design.md     # 3D five-layer reference framework
    ├── 04-lagos-case-study.md        # Walkthrough of the three 3D interface screens
    └── images/
        ├── 01-3d-framework.png
        ├── 02-system-architecture.png
        ├── 03-screenshot-1-live-junction.png
        ├── 04-screenshot-2-adaptive-allocation.png
        ├── 05-screenshot-3-city-command-centre.png
        └── src/                      # Editable SVG sources of every image
```

## 10. Project status

Concept and design stage, prepared for presentation to Lagos State stakeholders and international audiences.

**Project owner / contact:** _add your name, organisation and email here_
**License:** _add a license (for example CC BY 4.0 for documentation) before publishing_
