# Dual Commute Planner

## 📌 Overview

**Dual Commute Planner** helps two people who commute to different destinations find the most optimal place to live.  
It automatically generates candidate neighborhoods around the midpoint between the two destinations, calculates real travel times from Google Maps, and recommends the Top-N areas based on weighted scores.

- **Use Case Example**
  - Person A: going to school by transit.
  - Person B: going to university by car.
  - Compare the current home vs. candidate neighborhoods → show which location minimizes combined travel time.
- **Flexibility**
  - Each person can **choose their own mode of transport** (`driving`, `transit`, `walking`, or `bicycling`).
  - The system uses Google Maps values directly, so walking, transfers, and traffic are already included.

---

## 🛠️ How It Works

### 1. Inputs

- **Current home**: address or coordinates
- **Person A**: destination, transport mode, departure time
- **Person B**: destination, transport mode, departure time
- **Weights**: `wA`, `wB` (recommend sum = 1.0)
- **Optional**: baseline comparison flag, number of top results (`topN`), search radius (`radius_km`)

### 2. Candidate Area Generation

1. Compute **weighted midpoint** between A and B destinations
   - Can bias toward one person by adjusting `wA` vs. `wB`.
2. Define a **search radius** around the midpoint (e.g., 10 km).
3. Query OpenStreetMap (via Overpass API) for:
   - `place=neighbourhood | suburb | locality`
   - Major transit stations/stops (optional)
4. Convert polygons → **centroid coordinates** for each neighborhood.
5. Remove duplicates (e.g., merge if within 400–600m).
6. Final candidate pool: ~20–40 areas.

### 3. Travel Time Calculation

- Use Google Maps **Distance Matrix API**.
- For each candidate area:
  - Person A: candidate → A’s destination, mode chosen by user.
  - Person B: candidate → B’s destination, mode chosen by user.
- **Values used directly**:
  - Transit: `duration` (includes walking + transfers)
  - Driving: `duration_in_traffic` (requires departure time)
  - Walking/Bicycling: `duration`
- **Baseline**: current home → each destination, same settings.
- Departure time fixed (Toronto timezone, e.g., weekday 08:30) for reproducibility.
- Optional: include both AM and PM departure slots, then use `avg` or `max`.

### 4. Scoring

score = wA · timeA + wB · timeB

- Lower score = better.
- Δ values are computed relative to the baseline: `ΔA`, `ΔB`, `ΔScore`.

### 5. Output

- **Table / Cards** showing:
  - Candidate name
  - Travel time for A (minutes)
  - Travel time for B (minutes)
  - Combined score
  - Changes vs. baseline
  - Optional: clickable Google Directions links

---

## 📊 Example (Design Only)

| Area        | A Transit (min) | B Driving (min) | Score | ΔA  | ΔB  | ΔScore |
| ----------- | --------------- | --------------- | ----- | --- | --- | ------ |
| CurrentHome | 55              | 68              | 61.2  | –   | –   | –      |
| The Annex   | 43              | 72              | 58.0  | -12 | +4  | -3.2   |
| Leslieville | 50              | 60              | 55.0  | -5  | -8  | -6.2   |

---

## 📂 Repository Structure

dual-commute-planner/
├─ README.md # Full project description (this file)
├─ data/
│ ├─ raw/ # OSM extracts (Overpass results)
│ ├─ clean/ # Cleaned candidate list
│ └─ seeds/areas.csv # Final candidate list (id, name, lat, lon)
└─ examples/
├─ sample-request.json
└─ sample-result.json

---

## ⚙️ Operation Notes

- **Caching**: key = (origin, destination, mode, departure_slot), TTL = 15 min
- **Quota control**: batch Distance Matrix calls (`origins=N, destinations=2`)
- **Reproducibility**: fix departure date/time (e.g., weekday 08:30).
- **Candidate count**: aim for 20–40; expand radius gradually if too few.
- **Error handling**: if Google returns `ZERO_RESULTS`, mark as unavailable.

---

## 🚀 Roadmap

- **MVP**
  - Weighted midpoint + OSM candidate generation
  - Distance Matrix travel times
  - Score calculation & baseline comparison
- **Future Improvements**
  - Support AM/PM slots (avg vs. max policy)
  - Add rent index weighting
  - Corridor (route buffer)–based candidate generation
  - Map visualization (heatmaps, markers)

---

## 📑 Limitations

- Google Maps results vary by departure time → fixed time is required for consistency.
- Candidate neighborhoods depend on OSM data quality; some may be missing or duplicated.
- Excludes parking, on-campus walking, or cost of commuting.
- Rent affordability not included in this version.

---

## 📚 References

- [Google Maps Platform – Distance Matrix API](https://developers.google.com/maps/documentation/distance-matrix)
- [OpenStreetMap (OSM) – Overpass API](https://overpass-turbo.eu/)
