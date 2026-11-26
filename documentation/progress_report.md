# PSU PathFinder 3.0 – Project Progress (Laboratory Activity 15)

CpE114 Data Structures and Algorithms · BS CpE 2A · Group 3  
**Presentation:** 3 December 2026  
**Status recorded:** 26 November 2026 (update any row that changes before the presentation)

Proponents: Matthew David Q. Caoile · Frederick Michael D. Cabanilla · Keizer Alexus G. Paltep · Frankie Mae M. Damian · Jholan Froid Andrei P. Ramirez

## 1. Project progress checklist

| Feature | Status | Evidence | Specific Task |
|---|---|---|---|
| Official building registry | Completed | locations.json; test_data.py, test_api.py; Fig. 2 | Registered 14 IDs, names and legend colours; mapped “PBTI” to the single PTBI record |
| Campus map preparation | Completed | prepare_map.py (audit passed); Fig. 2–3 | Cropped the original map; aligned 3 annotated maps (≤ 0.81 px error) |
| Main Gate and entrances | Completed | entrances.json; audit (all dots ≤ 1.6 px) | Registered the red Main Gate and 17 blue-dot entrances |
| Original (purple) walkways | Completed | walkways.json; audit 97.3 % coverage | Traced 7 purple segments and 21 paved-road segments |
| Orange alternative paths | Completed | alternative_paths table; audit 98.5 % coverage | Traced 2 orange paths (6 segments) |
| Excel distance import | Completed | data_loader.py; test_data.py (25 tests) | Parsed 91 pairs (127 distances); N/A kept unavailable; 2 values flagged |
| SQLite database | Completed | database.py; test_database.py (19 tests); Table 3 | Created 9 tables with foreign keys, duplicate-safe imports and migrations |
| Graph and Dijkstra (heapq) | Completed | graph.py; test_routing.py (19 tests); Fig. 15 | Adjacency list, min-heap, predecessor dictionary; matched Floyd–Warshall on 182 pairs |
| Route lines avoid buildings | Completed | test_map_geometry.py (30 tests); Fig. 6 | Footprint collision check with retry on every drawn segment |
| Flask API | Completed | app.py; test_api.py (15 tests) | Route, map data and history endpoints with input validation and error codes |
| Website interface | Completed | templates, static; Fig. 4–10 | Home, Campus Map, About Project, Our Team, Route History; desktop and phone layouts |
| Route history | Completed | route_history table; Fig. 9 | Saved and listed successful searches; kept after restart |
| Quadrangle internal walkway (quadrangle_internal_alt) | In Progress | walkways.json; walkable_areas; QuadrangleAlternativePathTests (11 tests); Fig. 8, 12, 13 | Modelled, routable and tested with estimated lengths; measure its segments on site and confirm it is open to pedestrians |
| Automatic route calculation | Completed | app.js; test_api.py; Fig. 12 | Route requested as soon as start and destination are chosen; old line cleared |
| Walkway route options | Completed | graph.py walkway_route_options; Fig. 13 | Original, orange and Quadrangle options with View buttons; shortest flagged |
| Map-scale calibration | Completed | map_calibration table; test_map_geometry.py | 0.218 m/px from 90 measured main routes (middle half 0.209–0.271) |
| Entrance verification | In Progress | entrances.json (3 unverified) | Check 3 unverified doors; find doors of Canteen, Research Bldg. and Acad Bldg. 1 |
| Line follows Excel description | Completed | graph.py DESCRIPTION_RULES; Fig. 14 | “exit at back” uses the back entrance; “right of quad” uses the orange path behind Eng’g Bldg. 1 |
| Flagged measurements | In Progress | walking_routes (2 flagged); Table 2 | Re-measure CAE ↔ New Eng’g Bldg. (3 m) and Teacher’s Ed. ↔ DOST (8.52 m) |
| Deployment configuration | In Progress | render.yaml; test_deployment.py (18 tests) | Create the GitHub repository and the Render service from render.yaml |
| Online deployment (public URL) | Not Started | – | Run on Render with a persistent disk; verify history after redeploy; publish the URL |
| Walkway segment distances (on site) | Not Started | walkway_segments.distance_m = NULL | Measure each segment; Dijkstra then uses measured metres instead of estimates |
| User testing | Not Started | – | Short usability test with freshmen, transferees and visitors |

## 2. Preliminary test results

| Test | Input | Expected | Actual | Result |
|---|---|---|---|---|
| Normal route | Eng’g Bldg. 1 → PTBI | 70.71 m (measured alternative) | 70.71 m, line drawn on walkways | Pass |
| Multi-stop route | Main Gate → Eng’g Research Bldg. | Shorter than direct 253.04 m | 212.73 m via Eng’g Bldg. 2 | Pass |
| Flagged value | Teacher’s Ed. → DOST, flagged values ignored | Avoid the 8.52 m value | 48.24 m via School Canteen | Pass |
| Boundary: same place | PTBI → PTBI | Error, no route | SAME_LOCATION (HTTP 400); message shown (Fig. 7) | Pass |
| Error: unknown place | start = “nope” | Error, no route | INVALID_START (HTTP 404) | Pass |
| Unreachable vertex | Test graph with an isolated vertex | Error, no route | UNREACHABLE | Pass |
| No building crossing | Straight line Eng’g Bldg. 1 → PTBI | Rejected | Rejected; all 182 route lines collision-free | Pass |
| Correctness | All 182 ordered pairs | Same as Floyd–Warshall | Identical distances | Pass |
| Persistence | Restart the app | History kept | History kept | Pass |
| Line vs. description | Eng’g Bldg. 1 → PTBI (“exit at back”) | Line leaves by back door | Back entrance used (Fig. 14) | Pass |
| Quadrangle chosen when cheapest | Acad Bldg. 2 → PTBI | Shortest walkway option goes through the Quadrangle | ≈ 83.6 m via Quadrangle vs ≈ 122.7 m and ≈ 128.6 m | Pass |
| Quadrangle offered when not cheapest | Main Gate → SAC | Quadrangle option listed, not shortest | Listed and viewable; enters and leaves by different doors | Pass |
| Walkable area | Quadrangle walkway vs straight line across Eng’g Bldg. 1 | Walkway allowed, building blocked | As expected | Pass |
| Automatic routing | Change destination after a route | New route, old line removed | New route drawn; stale answers ignored | Pass |

Automated tests: **133 passed** (`python -m pytest tests -q`).

## 3. Quadrangle internal walkway – what still has to be supplied

- **Mandatory unresolved measurement:** on-site lengths of `s_quad_stub` (west porch), `s_quad_north`, `s_quad_south` and the three door connections (`s_quad_link_west`, `s_quad_link_ne`, `s_quad_link_back`). Until then Dijkstra uses map-scale estimates (≈ 84.7 m for the walkway; scale 0.218 m/px from 90 measured main routes).
- Enter the measured metres as `distance_m` in `walkways.json` and restart; the estimates are then replaced automatically.
- Confirm on site that the Quadrangle walkway is open to pedestrians.

## 4. Points the presentation must cover

- **Data flow:** Excel workbook + annotated maps → `data_loader.py` / `map_processor.py` → SQLite (11 tables) → `graph.py` (building graph with measured metres; walkway graph incl. the Quadrangle with measured-or-calibrated metres) → Flask `POST /api/route` → website (paper, Figure 1).
- **Time complexity:** one Dijkstra run is O((V + E) log V) with a binary heap and lazy deletion. Building graph: V = 14, E = 182 directed edges (Eng'g Bldg. 1 → PTBI: 4 vertices finalised, 39 edges examined). The Quadrangle option uses the portal method: 2 + P Dijkstra runs (P = 3 entrances), i.e. O((P + 2)(V + E) log V) on the walkway graph (V = 51 vertices, E = 110 directed edges from 55 walkable segments).
- **Live demo – normal operation:** choose Acad Bldg. 2, then PTBI → the route appears without pressing a button; the walkway options show the Quadrangle path is shortest (≈ 83.6 m) and draw it.
- **Live demo – boundary/error case:** PTBI → PTBI → "The starting location and the destination are the same."
- **Remaining tasks, member assignments and targets:** fill in who does each "In Progress" / "Not Started" row and its target date.
