# Delivery Route Planner

A Streamlit web app that optimizes last-mile delivery routes for vehicles using the **Vehicle Routing Problem with Time Windows (VRPTW)** algorithm.

---

## Features

- **Optimal route solving** via Google OR-Tools (falls back to greedy nearest-neighbour)
- **Multiple constraints** enforced simultaneously:
  - Max drop points per vehicle
  - Max tonnage per vehicle
  - Max crates per vehicle
  - Customer delivery time windows (slots)
  - Service time at each stop (loading + unloading + buffer + waiting)
- **Real road distances** via OSRM (free) or OpenRouteService (HGV profile, API key)
- **Round-trip or One-Way** route modes
- **Slot overlap control** — prevent the same delivery slot appearing twice on one route
- **Interactive map** with colour-coded routes and rich stop popups
- **Detailed routes table** — arrival time, full service time breakdown, travel to next stop
- **Route summary** — total distance, crates, service time, binding constraint explanation
- **CSV download** for both summary and detailed routes

---

## Screenshots

| Route Summary | Detailed Routes | Map |
|---|---|---|
| Vehicles, distance, crates, service time | Per-stop arrival, service breakdown, travel to next | Colour-coded polylines, hover/click popups |

---

## Installation

```bash
git clone https://github.com/Manojkumarninja/Delivery-Route-Planner.git
cd Delivery-Route-Planner
pip install -r requirements.txt
streamlit run app.py
```

---

## CSV Format

Your orders CSV must include these columns:

| Column | Description |
|---|---|
| `Latitude`, `Longitude` | Customer coordinates |
| `FC Latitude`, `FC Longitude` | Fulfillment centre / depot coordinates |
| `Slot` | Delivery window e.g. `5:00 AM - 6:00 AM` |
| `Tonnage` or `OrderKg` | Order weight in kg |
| `TotalCrates` or `Crates` | Number of crates for this order |
| `Customer` | Customer name |
| `CustomerId` | Customer ID |

Sample files are included: `WS 26Mar Orders WithCrates.csv`

---

## Configuration

All parameters are set in the sidebar:

### Vehicle Parameters
| Parameter | Default | Description |
|---|---|---|
| Number of Vehicles | 7 | Fleet size |
| Max Drop Points / Vehicle | 4 | Maximum stops per route |
| Max Tonnage / Vehicle | 1500 kg | Weight capacity |
| Max Crates / Vehicle | 90 | Crate capacity |
| Vehicle Speed | 20 km/hr | Used for all travel time calculations |

### Service Time (at each customer stop)
| Parameter | Default | Description |
|---|---|---|
| Loading Time / Crate | 30 sec | Time to load each crate at the customer |
| Unloading Time / Crate | 45 sec | Time to unload each crate at the customer |
| Buffer Time / Customer | 3 min | Fixed buffer per stop |
| Waiting Time / Customer | 5 min | Fixed waiting time per stop |
| Max Service Time / Customer | 45 min | Cap on total service time per stop |

### Other Settings
- **Solver** — OR-Tools (optimal, 30s limit) or Greedy (instant)
- **Distance Method** — OSRM / OpenRouteService / Haversine
- **Slot Overlap** — Allow or prevent duplicate slots on the same route
- **Trip Type** — Round Trip (return to FC) or One-Way

---

## How It Works

1. Upload your orders CSV
2. Configure vehicle and service time parameters in the sidebar
3. Click **Optimize Routes**
4. View results across three tabs:
   - **Route Summary** — one row per vehicle with totals
   - **Detailed Routes** — one row per customer stop with full breakdown
   - **Map** — interactive map with hover/click popups per stop

---

## Tech Stack

- [Streamlit](https://streamlit.io/) — UI
- [Google OR-Tools](https://developers.google.com/optimization) — VRP solver
- [Folium](https://python-visualization.github.io/folium/) — interactive maps
- [OSRM](http://project-osrm.org/) — free real road distances
- [OpenRouteService](https://openrouteservice.org/) — HGV road distances (API key required)
- Pandas, NumPy — data processing
