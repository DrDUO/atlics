# ATLICS — System Architecture

ATLICS follows a **modular, hybrid IoT – Edge – Cloud** model designed for Lagos-specific challenges such as **power instability** and **traffic variability** (danfo buses, okadas). It prioritises **low-latency local control** at each intersection while enabling **central cloud oversight** for city-wide synchronisation.

![System architecture](images/02-system-architecture.png)

## 1. Components

### Junction (edge node)
| Module | Responsibility |
|---|---|
| IP cameras | Primary visual input for CV queue counting |
| Loop sensors | Presence and density; redundancy for vision |
| GPS / probe data | Additional congestion cue from buses and fleets |
| Vehicle detector | CV inference (e.g. YOLO) every 5–10 s |
| Queue estimator | Converts detections to per-lane queue length and density |
| Adaptive allocator | ML-assisted proportional green-time allocation |
| Fallback controller | Fixed-time plan used on power or connectivity failure |
| Local buffer / logger | Stores data and keeps working offline |
| Privacy filter | Anonymises video on-device |
| Signal controller | Phase timing, lamp driver, safety interlocks |
| Power system | Solar + battery + grid / UPS |

### Transport
MQTT over TLS across 4G / 5G / Wi-Fi backhaul, with Zigbee for local sensor meshes.

### Cloud command
| Module | Responsibility |
|---|---|
| Ingestion and message broker | Device registry, authentication, telemetry intake |
| Data platform | Time-series database, data lake, audit logs |
| ML services | Queue prediction, anomaly / accident detection, model training and registry |
| City sync engine | Green-wave coordination, emergency-vehicle priority, corridor plans |
| API gateway | REST / WebSocket access with role-based control |
| Applications | Web dashboard, mobile app, manual override, analytics |

## 2. Control loop (per junction)

```mermaid
flowchart LR
    A[Cameras + loop sensors + GPS] --> B[Vehicle detector<br/>YOLO, every 5-10 s]
    B --> C[Queue estimator]
    C --> D[Adaptive allocator<br/>proportional green time]
    D --> E[Signal controller]
    E --> F[Traffic lights]
    C -. telemetry .-> G[(Cloud)]
    G -. plans + model updates .-> D
    H[Fallback fixed-time plan] -. on failure .-> E
```

## 3. Edge ↔ cloud data flow

```mermaid
sequenceDiagram
    participant S as Sensors
    participant E as Edge controller
    participant C as Cloud
    participant O as Operator
    S->>E: video frames, loop and GPS data
    E->>E: detect, estimate queues, allocate green
    E->>C: anonymised counts, queue stats, health (MQTT/TLS)
    C->>C: predict queues, detect anomalies, plan corridors
    C->>E: coordinated plans, updated ML model
    O->>C: monitor, override, dispatch alerts
    C->>E: override command (logged)
```

## 4. Fallback state machine

```mermaid
stateDiagram-v2
    [*] --> Adaptive
    Adaptive --> CloudLost: connectivity lost
    CloudLost --> Adaptive: link restored
    Adaptive --> Fixed: sensor failure or power fault
    CloudLost --> Fixed: sensor failure or power fault
    Fixed --> Adaptive: sensors healthy and power stable
    Adaptive --> Manual: operator override
    Fixed --> Manual: operator override
    Manual --> Adaptive: override released
```

- **Adaptive:** normal queue-aware control, cloud-synchronised.
- **CloudLost:** edge continues adaptive control locally using last known coordination plan.
- **Fixed:** safe fixed-time plan when sensing or power is unreliable.
- **Manual:** operator control; every action is logged with operator ID and time.

## 5. Design principles

1. **Local first:** safety-critical decisions never depend on the cloud.
2. **Graceful degradation:** adaptive → local adaptive → fixed-time.
3. **Modularity:** each function is a container; swap or upgrade without redesign.
4. **Start small, scale out:** one junction works standalone; more junctions add coordination.
5. **Privacy by design:** video processed on the edge and anonymised.
6. **Observability:** every decision is logged and explainable on the dashboard.

## 6. Deployment and scaling

- Container images (e.g. Docker) for edge and cloud services; over-the-air updates.
- Staged roll-out: pilot junction → corridor → district → city.
- Cloud services can scale horizontally as junction count grows.

## 7. Security and privacy

- TLS for all links, device authentication, signed software updates.
- Role-based access control and full audit trail.
- On-device anonymisation; only counts and statistics leave the junction by default.
