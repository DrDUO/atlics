# ATLICS — Lagos State Case Study (3D Interface Walkthrough)

**Scenario:** Thursday evening peak, Lagos. Mixed traffic, rising queues, an incident on a key approach and a local power outage — the conditions fixed-time signals handle worst.

> All screens are **concept UI mock-ups with illustrative data**. Junction names are used as well-known congestion locations; layouts, queue counts and KPIs are not field measurements.

---

## Screen 1 — Live junction digital twin (Ojuelegba)

![Screen 1](images/03-screenshot-1-live-junction.png)

**What you see**
- A 3D isometric twin of the junction with queue zones coloured by severity (red heavy, amber moderate, green light).
- CV detection boxes on danfo, okada, cars, trucks and BRT, with confidence scores.
- Floating tags per approach: queue length, signal state and wait time.
- Right panel: queue bars, the **120 s adaptive plan versus the 28 s-per-approach fixed baseline**, detected traffic mix, and edge-node health (latency, cloud link, power, fallback, privacy).

**What it demonstrates**
- The south approach holds a queue of 20, so it receives the longest green (46 s) instead of 28 s.
- Lane-splitting okadas are counted, not ignored.
- The node runs on solar + battery while the grid is off, with the fixed-time fallback armed.

---

## Screen 2 — Adaptive allocation vs fixed-time (Oshodi Interchange)

![Screen 2](images/04-screenshot-2-adaptive-allocation.png)

**What you see**
- The junction in adaptive mode with the East queue (18) peaking.
- KPI cards: projected change in wait time, throughput, longest queue and fuel / CO2.
- Wait-time curves for fixed-time and ATLICS across the 16:30–19:00 peak.
- Green-time split (fixed 28 / 28 / 28 / 28 versus adaptive E 52 / W 28 / S 18 / N 14).
- ML queue forecast for the East approach and the edge decision log.

**What it demonstrates**
- Green time follows demand and is extended *before* the predicted peak.
- Decisions are transparent: every adjustment appears in the log.
- Projected improvement sits within the **20–40%** wait-time reduction range cited for global simulation models.

---

## Screen 3 — City-wide command centre (Mainland – Island – Lekki)

![Screen 3](images/05-screenshot-3-city-command-centre.png)

**What you see**
- A 3D map of the Mainland, Lagos Island / Victoria Island and Lekki Peninsula with the bridges between them.
- Junction nodes colour-coded by status; roads heat-mapped by congestion.
- An incident marker with an **emergency green-wave corridor** for an ambulance.
- A fallback-mode node (grid outage) shown in grey.
- Network status, corridor status, alert feed and operator controls (manual override, push plan, dispatch alert).

**What it demonstrates**
- Edge nodes act locally while the cloud coordinates the city.
- Anomaly detection reports an incident and triggers priority routing.
- Resilience: one node loses grid power and continues safely in fallback mode.
- Operators remain in control, with every override logged.

---

## Suggested demo narrative (3 minutes)

1. **Problem (30 s):** equal green times strand long queues.
2. **Screen 1 (60 s):** the junction sees the queue and gives the longest green to it.
3. **Screen 2 (45 s):** adaptive vs fixed-time results and the ML forecast.
4. **Screen 3 (45 s):** city scale, incident response and resilience.

## Metrics to validate in a pilot

Average wait time, throughput per cycle, maximum queue length, travel-time reliability, fuel / emissions proxy, fallback activation rate, and detection accuracy by vehicle class.
