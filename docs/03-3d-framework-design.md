# ATLICS — 3D Reference Framework

The 3D framework presents ATLICS as **five stacked layers**, each with a clear responsibility, flanked by two **cross-cutting concerns**.

![3D reference framework](images/01-3d-framework.png)

## Layers (bottom to top)

| # | Layer | Role | Typical technologies |
|---|---|---|---|
| 1 | **Perception** | Sense the road: count danfo, okada, cars, BRT and trucks every 5–10 s with redundant sensing | IP cameras, loop sensors, GPS / probe data |
| 2 | **Edge Intelligence** | Decide locally: vision inference, queue estimation, adaptive allocation, fixed-time fallback | Raspberry Pi-class hardware, YOLO, local buffer |
| 3 | **Connectivity** | Move data securely and with low latency between sensors, junctions and cloud | MQTT, Zigbee, 4G / 5G, Wi-Fi, TLS |
| 4 | **Cloud Intelligence** | Think city-wide: ML prediction, incident detection, green-wave sync, model registry | Containers (Docker), time-series DB, ML services |
| 5 | **Application and Control** | Let people see and steer: dashboards, analytics, manual override, alerts | Web dashboard, mobile app, open API |

## Cross-cutting concerns

- **Security and privacy:** encryption in transit, anonymised video, role-based access.
- **Power resilience:** solar + battery + grid, with automatic fixed-time fallback.

## Information flow

- **Upwards (cyan):** telemetry and detections from sensors to edge, cloud and operators.
- **Downwards (amber):** control commands, coordinated plans and model updates.

## How to read the 3D view

Each slab is a layer; objects on the slab represent that layer's contents (cameras and loop sensors, edge chips, antenna masts, server racks, dashboards). The vertical beams show the two-way flow between layers. The framework maps one-to-one to the modules in [02-architecture.md](02-architecture.md).

## Presenting it internationally

- Use it as the **opening framing slide**, then zoom into the architecture diagram.
- Emphasise that the design is **modular and standards-based**, so it can be adapted by other cities.
- Source SVGs are in [`images/src/`](images/src/) and can be edited for other branding.
