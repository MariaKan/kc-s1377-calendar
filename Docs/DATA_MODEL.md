# KC S1377 Calendar - Data Model

## Overview

This document describes the data structures used by KC S1377 Calendar.

The purpose of the data model is to keep event information, historical records and predictions separated and organized.

---

# 1. Event Model

Location:

```
data/events.json
```

Purpose:

Stores all tracked King's Choice events.

---

## Event Fields

| Field | Type | Description |
|---|---|---|
| id | string | Unique event identifier |
| name | string | Event name |
| type | string | Event category |
| server | string | Tracked server |
| duration_days | number | Expected event duration |
| status | string | Current tracking status |
| notes | string | Additional information |

---

## Event Types

Supported categories:

- ranking
- minigame
- cross-server
- alliance
- resource
- special

---

## Example

```json
{
  "id": "charm-ranking",
  "name": "Charm Ranking",
  "type": "ranking",
  "server": "S1377",
  "duration_days": 3,
  "status": "tracked",
  "notes": "Event rotation tracking"
}
```

---

# 2. History Model

Location:

```
data/history.json
```

Purpose:

Stores confirmed historical event occurrences.

---

## History Fields

| Field | Type | Description |
|---|---|---|
| event_id | string | Related event |
| start_date | date | Event start date |
| end_date | date | Event end date |
| source | string | Data source |
| notes | string | Additional information |

---

## Example

```json
{
  "event_id": "charm-ranking",
  "start_date": "2026-08-05",
  "source": "player tracking",
  "notes": "Confirmed occurrence"
}
```

---

# 3. Prediction Model

Location:

```
data/predictions.json
```

Purpose:

Stores future predictions separately from confirmed data.

---

## Prediction Fields

| Field | Type | Description |
|---|---|---|
| event_id | string | Related event |
| predicted_date | date | Estimated date |
| confidence | number | Confidence percentage |
| calculation | string | Prediction method |
| status | string | Prediction status |

---

## Example

```json
{
  "event_id": "charm-ranking",
  "predicted_date": "2026-08-19",
  "confidence": 85,
  "calculation": "rotation analysis",
  "status": "estimated"
}
```

---

# 4. Snapshot Model

Location:

```
snapshots/
```

Purpose:

Stores historical project states.

---

## Snapshot Contents

A snapshot may contain:

- Event database state
- Historical data state
- Predictions
- Notes
- Analysis results

---

## Snapshot Example

```
snapshots/

2026/

08-06/

events.json
history.json
predictions.json
notes.md
```

---

# Data Separation Rules

The project follows strict separation:

## Confirmed Data

Stored in:

```
history.json
```

Contains only verified events.

---

## Predictions

Stored in:

```
predictions.json
```

Contains estimated future events.

---

## Analysis

Stored separately from raw data.

Predictions must never overwrite confirmed history.

---

# Future Extensions

Planned additions:

- Event rotation scoring
- Automatic confidence calculation
- Reward tracking
- Player strategy recommendations
- Calendar synchronization