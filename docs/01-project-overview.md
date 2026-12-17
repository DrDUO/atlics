# ATLICS — Project Overview and Descriptive Analysis

## 1. Summary

**ATLICS (Adaptive Traffic Light Control System)** replaces rigid fixed-time signal plans with **queue-aware, machine-learning-assisted control**. It detects vehicle queues in real time, assigns green time in proportion to demand, coordinates junctions across the city, and degrades safely to fixed-time operation when power or connectivity fails. It is designed specifically for **Lagos State**, where mixed traffic (danfo buses, okadas, BRT, trucks, private cars) and unreliable power are the norm.

## 2. The problem

Existing signals in Lagos use **"time-sharing"**: every lane gets equal time regardless of how many vehicles are waiting.

- **Inefficiency:** no adaptation to actual queue lengths.
- **Gridlock:** heavy lanes stay blocked while empty lanes get green lights.
- **Driver frustration and waste:** idling in long queues burns fuel, raises emissions and costs commuters productive time.

## 3. The solution

| Pillar | Description |
|---|---|
| **Technology stack** | Computer Vision (CV) and IoT sensors detect vehicle queues in real time |
| **Dynamic allocation** | A machine-learning algorithm assigns green time proportionally to queue length (e.g. a 20-vehicle queue is prioritised over a 5-vehicle queue) |
| **Decentralised execution** | Edge computing handles immediate local adjustments; cloud integration provides city-wide synchronisation |

## 4. Unique features — in depth

1. **Real-time queue detection.** Cameras running CV models (e.g. YOLO) count vehicles every 5–10 seconds and measure lane density. Inductive loop sensors and GPS data add accuracy and redundancy, so one failed sensor does not blind the junction.
2. **Dynamic time allocation.** Green duration is extended for busy lanes and balanced against the overall cycle, preventing lane starvation.
3. **Machine-learning integration.** ML predicts queue growth and flags anomalies such as accidents, enabling proactive control and emergency-vehicle prioritisation.
4. **Fallback mechanisms.** During power or connectivity failures the controller reverts to a fixed-time plan, keeping the junction predictable and safe.
5. **Scalability and modularity.** Containerised deployment (e.g. Docker) lets the system start at one junction and expand without redesign; updates roll out as container images.
6. **User interface and monitoring.** Web and mobile dashboards provide real-time monitoring, logging, analytics and manual override control.
7. **Security and privacy.** Encrypted communication and privacy-focused video processing (data anonymisation).
8. **Lagos-specific design.** The architecture explicitly addresses power instability and traffic variability such as danfo buses and okadas, including lane-splitting two-wheelers that conventional detectors often miss.

## 5. Fixed-time vs ATLICS

| Aspect | Fixed-time (today) | ATLICS |
|---|---|---|
| Green allocation | Equal per approach | Proportional to measured queue |
| Reaction to demand change | None until re-timed manually | Every 5–10 s cycle of sensing |
| Incident handling | Unaware | Anomaly detection and operator alert |
| Emergency vehicles | Manual intervention | Priority corridor / green wave |
| Power or network failure | Unaffected, but also inflexible | Automatic fixed-time fallback |
| Monitoring | Field inspection | Live dashboards, logs, analytics |
| Scaling | Per-junction manual timing | Containerised, junction to city |

## 6. Reference allocation logic (proposed design)

The slides specify *proportional* allocation by queue length. One transparent way to express it:

```
pool   = C - L - n * g_min
g_i    = min( g_max,  g_min + pool * (w·Q_i) / Σ_j (w·Q_j) )
```

- `C` cycle length, `L` lost time, `n` number of approaches, `g_min` / `g_max` minimum / maximum green.
- `Q_i` queue on approach *i*, optionally weighted by vehicle class `w` (a bus or truck occupies more road than a motorcycle).
- **Starvation guard:** any approach unserved beyond a maximum waiting time is promoted in the next cycle.

Worked example (C = 120 s, L = 8 s, n = 4, g_min = 8 s; queues S 20, W 12, E 9, N 6):
pool = 120 − 8 − 32 = 80 s → S ≈ 42 s, W ≈ 28 s, E ≈ 23 s, N ≈ 18 s.
In the 3D screens the ML layer further adjusts these values for *predicted* arrivals (e.g. S = 46 s), which is why the displayed numbers differ slightly from the base formula.

## 7. Anticipated impact

- **20–40% reduction in average wait times** (estimate from global simulation models; to be validated by a Lagos pilot).
- Lower fuel consumption and carbon emissions.
- Higher commuter productivity and a more predictable journey time.

## 8. Stakeholders

Lagos State traffic management authorities, transport and road agencies, emergency services, BRT and public-transport operators, commuters and logistics companies, and technology and power partners.

## 9. Key risks and mitigations

| Risk | Mitigation |
|---|---|
| Grid power outages | Solar + battery + UPS at each node; automatic fixed-time fallback |
| Poor connectivity | Edge autonomy: junctions decide locally and buffer data |
| Camera occlusion, rain, night | Redundant loop sensors and GPS; model retraining on local data |
| Mixed, informal traffic (okada lane-splitting) | Lagos-specific training data and vehicle classes |
| Privacy concerns | On-device processing, anonymisation, no raw video leaving the edge by default |
| Cyber security | Encrypted links, device authentication, role-based access, audit logs |
| Public acceptance | Phased pilot, transparent KPIs, manual override for operators |

## 10. Next steps

Site survey of candidate junctions → baseline data collection → edge prototype with fallback → pilot with measured KPIs (wait time, throughput, queue length, fuel) → corridor expansion.
