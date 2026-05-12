[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/-HC-VniT)

# Week 7: Moonlight Festival Control Booth 🌙🎪

## Overview
This project uses Python's `heapq` module to manage and prioritize festival alerts through a priority queue system.

---

## Functions

### `order_festival_alerts(alerts)`
Returns alert titles in order from most urgent to least urgent.
- Smaller priority numbers are handled first.

### `order_festival_alerts_stable(alerts)`
Returns alert titles in priority order while preserving the original input order for alerts with the same priority.

### `top_k_festival_alerts(alerts, k)`
Returns the titles of the `k` most urgent alerts.
- Returns an empty list if `k <= 0`
- Returns all alerts if `k` is larger than the number of alerts

### `peek_next_festival_alert(alerts)`
Returns the title of the next alert to handle **without** modifying the original list.
- Returns `None` if the alerts list is empty

---

## How It Works
Each alert is a tuple of `(priority, title)`. The `heapq` module treats lower numbers as higher priority, so an alert with priority `1` is handled before priority `5`.

---

## Example Usage

```python
alerts = [
    (3, "Stage lighting flicker"),
    (1, "Power outage at main stage"),
    (2, "Sound system feedback"),
]

print(order_festival_alerts(alerts))
# ['Power outage at main stage', 'Sound system feedback', 'Stage lighting flicker']

print(order_festival_alerts_stable(alerts))
# ['Power outage at main stage', 'Sound system feedback', 'Stage lighting flicker']

print(top_k_festival_alerts(alerts, 2))
# ['Power outage at main stage', 'Sound system feedback']

print(peek_next_festival_alert(alerts))
# 'Power outage at main stage'
```

---

## Technologies Used
- Python 3
- `heapq` module (built-in)

---

## Author
**Istiak Sopnil**  
Ulsan College — English Program  
Week 7 Assignment