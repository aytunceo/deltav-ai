# DeltaV AI: Abnormal Event Detection and Operator Advisory System

Graduation project (Computer Engineering, Fenerbahçe University, 2026).

Standard DCS alarms tell the operator *what* happened, not *why*. This system reads live process data from a DeltaV DCS, identifies the fault scenario and shows the operator a summary, possible causes and recommended actions on a web dashboard and via Telegram. It is **read-only**: nothing is written back to the controller.

> The process (two tanks, on/off valve, pump, flow control loop) is simulated on DeltaV v15 in a virtual machine. Source code is not published.

## Architecture

```mermaid
flowchart LR
    A[DeltaV DCS] -->|OPC DA| B[Python collector]
    B --> C[(SQL Server)]
    C --> D[Node.js rule engine]
    D <--> E[Random Forest + Isolation Forest]
    D --> F[Web dashboard]
    D --> G[Telegram alert]
    H[Fine-tuned GPT-2 Medium] -->|pre-generated advice| C
```

## Fault scenarios
1. Pump running, no flow
2. Valve mismatch
3. Both tanks at critical level
4. Control loop saturation
5. Flow without pump

## Results

| Model | Role | Accuracy | F1 |
|---|---|---|---|
| Random Forest (100 trees, 80/20 split) | Scenario classification | 99.93% | 0.9991 (macro) |
| Isolation Forest | Anomaly detection | 94.36% | 0.951 |

8 process tags, 7,090 samples selected from about 124,000 records (class sizes are uneven: 129 to 3,000 per class).

**Reading these numbers:** the scenarios are rule-based and simulated, so the tag values are clearly separable. The scores should not be expected on a real plant.

## Screenshots

### DeltaV Operate HMI
![HMI](01_deltav_hmi.png)

### Control module (FIC-102)
![Control module](02_control_module.png)

### Web dashboard
![Dashboard](03_dashboard.png)

### Telegram alert
<img src="04_telegram_alert.jpg" width="320" alt="Telegram alert">
