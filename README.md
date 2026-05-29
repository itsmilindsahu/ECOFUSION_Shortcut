# ECOFUSION — iOS Shortcut for Campus Energy Monitoring

> **Award:** Rank 5 — Hack Beyond Limits 2025 (Solo, 1000+ participants)

![iOS](https://img.shields.io/badge/iOS-Shortcut-black?style=flat-square&logo=apple)
![Platform](https://img.shields.io/badge/platform-iPhone%20%7C%20iPad-blue?style=flat-square)

An Apple Shortcut that makes campus energy usage **transparent and actionable in seconds** — delivering a personalised electricity consumption report directly to your email, with anomaly flags and cost forecasts. Built solo as the complete system: optical sensing, statistical inference, and this iOS interface layer.

---

## What It Does

ECOFUSION is the iOS-native interface for a broader energy monitoring system that combines:
- **Optical sensing** (appliance-level inference from power signatures)
- **Time-series pattern recognition** (consumption behaviour modelling)
- **Regression-based cost forecasting**
- **Statistical anomaly detection** (idle load identification)

This Shortcut provides the **user-facing access point**: students, residents, and admins get a live energy report without opening any app.

---

## System Flow

```
User triggers Shortcut (iPhone / iPad)
        │
        ▼
┌─────────────────────────────────┐
│   ECOFUSION.shortcut            │
│                                  │
│  1. Fetch live consumption data  │
│     from campus energy endpoint  │
│  2. Parse appliance breakdown    │
│  3. Run cost forecast            │
│     (regression model output)    │
│  4. Flag anomalies               │
│     (idle loads, spikes)         │
│  5. Compose energy report        │
│  6. Send to user email           │
└─────────────────────────────────┘
        │
        ▼
  📧 Energy Report in Inbox
  (consumption · cost · anomalies · tips)
```

---

## Installation

1. Download `ECOFUSION.shortcut`
2. Open in the **Shortcuts** app on iOS
3. Run through the setup flow
4. Check your email for the energy report

---

## Context

ECOFUSION was built as a complete solo project for the Hack Beyond Limits 2025 hackathon. The full system includes:
- Optical sensing hardware integration
- Time-series anomaly detection backend
- This iOS shortcut as the user interface layer

The shortcut abstracts the backend complexity into a one-tap action accessible to non-technical users (students, wardens, facility managers).
