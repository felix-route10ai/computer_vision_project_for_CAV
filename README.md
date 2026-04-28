# CAV Road Readiness — Computer Vision Pipeline
### Route10 AI · Proof of Concept

A research notebook that asks: *can we use computer vision and open-source road data to identify where the UK's road network is — and isn't — ready for autonomous vehicles?*

The project runs end-to-end from a pair of postcodes to an interactive risk map and a CAV-optimised route, using Google Street View, YOLOv8, OSMnx, and the Route10 readiness API.

---

## Design Brief

### Problem
Connected Autonomous Vehicles (CAVs) depend on high-quality road infrastructure — clear lane markings, visible signage, predictable geometry. Today there is no fast, scalable way to assess which roads meet that bar and which don't. Manual survey is slow; satellite imagery misses ground-level detail.

### Approach
1. **Sample the route** at 50 m intervals using the Google Maps Directions API.
2. **Flag candidate POIs** geometrically — sharp bearing changes (curves / junctions) and spacing anomalies (lane merges).
3. **Capture Street View images** at each POI, oriented in the direction of travel.
4. **Train a YOLOv8 detector** on manually-annotated images to recognise road features (roundabouts, tunnels, lane merges, construction zones, etc.).
5. **Score each detection** against the Route10 readiness taxonomy (COMPLIANT / MODERATE / CRITICAL).
6. **Optimise the route** by injecting readiness scores as edge costs into the OSM road graph and running Dijkstra — finding the path that balances distance and AV safety in a single pass.
7. **Visualise** everything on an interactive Folium map with a green/amber/red readiness overlay.

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| 50 m resampling interval | Uniform Street View density regardless of road curvature; ~4,000 images for a 200 km route |
| YOLOv8 nano | Fast to fine-tune on a small annotated set; 640 px input matches Street View download resolution |
| Stratified annotation sample | Rare classes (tunnels, construction) not under-represented in the 200-image training set |
| KD-tree edge snapping | Avoids O(edges × segments) brute-force loop on 900k+ OSM edges |
| COMPLIANT ×0.85 / CRITICAL ×1.40 cost multipliers | Reward AV-ready roads, penalise unsafe corridors — single Dijkstra pass, no post-processing |
| Mock data fallback | Notebook runs fully offline when the Route10 API is unavailable |

---

## Pipeline Overview

```
Cells 1-2   Route extraction
            Google Maps Directions API → polyline decode → 50 m resample
                        ↓
Cells 3-4   POI detection (geometric heuristics)
            Bearing change > 45° → curve/junction
            Spacing change > 10 m, heading change < 20° → lane merge
                        ↓
Cells 5-6   Street View image capture
            640×640 px, heading-aligned, retry-safe, resume-safe
                        ↓
Cell  7     Annotation sample
            Stratified 200-image subset → Roboflow / CVAT labelling
                        ↓
Cells 8-9   YOLOv8 training
            Fine-tune yolov8n on annotated dataset (50 epochs, 640 px)
                        ↓
Cells 10-12 Inference + metadata assembly
            Run model on full image set → join detections to lat/lng
                        ↓
Cell  13    Streamlit risk map
            Interactive map with CRITICAL / MODERATE / LOW risk markers
                        ↓
Cells 15-17 CAV-optimised routing
            OSMnx graph + Route10 readiness scores as edge costs
            Dijkstra (distance) vs Dijkstra (CAV cost) comparison
            Folium map with readiness band overlay
```

---

## Route10 Readiness API

The Route10 API scores road segments on a 0–100% scale:

| Band | Score | Cost multiplier | Effect on routing |
|------|-------|----------------|-------------------|
| COMPLIANT | ≥ 75% | × 0.85 | Cheaper — algorithm prefers these roads |
| MODERATE | 50–74% | × 1.00 | Neutral |
| CRITICAL | < 50% | × 1.40 | Penalised — avoided unless no alternative |

**Live API base URL:**
```
https://route10-cav-api-494243287657.europe-west2.run.app
```

See [API_README.md](API_README.md) for full endpoint documentation and code examples.

---

## Quick Start

### Prerequisites
- Python 3.11+
- Google Maps API key (Directions + Street View Static APIs enabled)
- Roboflow account for annotation (free tier sufficient)

### Install dependencies
```bash
pip install googlemaps polyline pandas geopy geopandas shapely \
            pillow requests ultralytics tqdm \
            osmnx networkx folium scikit-learn scipy
```

### Run the notebook
Open `CAV_OSM_Feature_Extractor.ipynb` in Jupyter or VS Code and run cells top-to-bottom, filling in the `<your ...>` placeholders with your paths and API keys.

Cells 15–17 (CAV routing + map) can be run independently — they fall back to `mock_cav_readiness_data.json` if the Route10 API is unreachable and to a bounding-box OSM download if the Google Maps route (cell 2) has not been run.

### View the output map
After cell 17, the map is saved to `cav_route_map.html`. Open it directly in any browser (no server required).

---

## Project Structure

```
computer_vision_project_for_CAV/
├── CAV_OSM_Feature_Extractor.ipynb   # Main pipeline notebook
├── main.py                           # Route10 FastAPI application
├── mock_data_generator.py            # Generates mock_cav_readiness_data.json
├── mock_cav_readiness_data.json      # Offline fallback for Route10 API
├── cav_route_map.html                # Generated Folium map (gitignored if large)
├── requirements.txt                  # Python dependencies for the API
├── Dockerfile                        # Container config for Cloud Run deployment
├── API_README.md                     # Route10 API endpoint documentation
└── frontend/                         # Streamlit dashboard
```

---

## Detected Feature Classes

| Class | Risk band | Description |
|-------|-----------|-------------|
| `roundabout` | CRITICAL | Complex multi-lane yield geometry |
| `tunnel` | CRITICAL | Restricted GPS, lighting changes |
| `lane_merge` | CRITICAL | Lane count reduction |
| `construction_zone` | CRITICAL | Temporary signage, altered geometry |
| `junction` | MODERATE | Complex priority / signal logic |
| `curve` | MODERATE | High bearing change |
| `pedestrian_crossing` | MODERATE | Unpredictable pedestrian behaviour |
| `obscured_signage` | MODERATE | Partially visible / damaged signs |
| `multiple_lanes` | MODERATE | Wide roads with lane-change decisions |
| `bus_stop` | LOW | Stationary vehicle hazard |
| `parked_cars` | LOW | Lateral clearance reduction |
| `no_hard_shoulder` | LOW | Limited recovery space |

---

## Local API Development

```bash
# Generate fresh mock data
python mock_data_generator.py

# Start API server
uvicorn main:app --host 0.0.0.0 --port 8080 --reload
```

The notebook's cell 16 will automatically connect to `http://localhost:8080` when the server is running.

---

## Contact

- **Company:** Route10 AI Ltd
- **Email:** felix@route10ai.com
- **Website:** route10ai.com
- **Status:** Proof of Concept / Research

---

*Supporting the UK's transition to safe, autonomous, zero-emission mobility.*
