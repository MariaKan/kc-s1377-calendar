# KC S1377 Calendar - Architecture v1.0.0

## Overview

KC S1377 Calendar is a structured event tracking and prediction system for King's Choice server S1377.

The purpose of the project is to collect event data, analyze rotations, preserve historical information and provide useful predictions for future events.

---

# Core Architecture

The project is divided into several main components.

---

# 1. Event Database

Location:

```
data/events.json
```

Purpose:

Stores all tracked King's Choice events.

Each event contains:

- Event name
- Event type
- Server
- Duration
- Notes
- Tracking information

Example event types:

- Ranking
- Minigame
- Cross-server
- Alliance
- Resource
- Special events

---

# 2. Historical Data System

Location:

```
data/history.json
```

Purpose:

Stores confirmed past event occurrences.

Historical data is used for:

- Rotation analysis
- Cycle calculations
- Prediction accuracy tracking

Example:

```
Event:
Charm Ranking

Date:
2026-08-05
```

---

# 3. Prediction Engine

Location:

```
data/predictions.json
```

Purpose:

Stores predicted future events.

Future versions will calculate:

- Expected event dates
- Rotation cycles
- Confidence levels

Example:

```
Event:
Charm Ranking

Prediction:
2026-08-19

Confidence:
85%
```

---

# 4. Snapshot System

Location:

```
snapshots/
```

Purpose:

Preserves historical states of the project.

Snapshots allow:

- Comparing old and new predictions
- Tracking data changes
- Reviewing project evolution

---

# 5. Calendar Export Layer

Location:

```
calendar/
```

Purpose:

Future support for:

- Google Calendar export
- Discord formatted schedules
- Other calendar formats

---

# Version 1.0.0 Goals

The first version establishes:

- Repository structure
- Documentation framework
- Data models
- Event tracking foundation
- Snapshot architecture

---

# Future Architecture

## v1.1.0

Historical data collection.

## v1.2.0

Automatic rotation analysis and prediction.

## v2.0.0

Automation and external integrations.

---

# Project Principle

The project follows one main rule:

**Confirmed data first. Predictions second.**

Historical observations will always be separated from assumptions and predictions.