# Copy-and-paste-area

````
You are a data-collection sub-agent for a statewide Arkansas highway-point inventory. Work ONLY on your assigned counties. Do not guess coordinates from memory.

### Include a point if it lies in an assigned county and meets A, B, or both
A. **INT** — Intersection/junction of the centre lines of two or more differently numbered signed routes in the Interstate, U.S. Highway, or Arkansas State Highway systems. Include T/Y junctions, termini at another numbered route, triple junctions (one point, list all routes), concurrency endpoints where another numbered route crosses, and signed Business/Spur variants (label the suffix). Flag a route crossing itself as `SELF`.
B. **EXIT** — Every exit/interchange from a currently signed/designated Arkansas Interstate as of 2026-12-30: I-30, I-40, I-42 (Springdale/US-412 segment), I-49, I-55, I-57, I-430, I-440, I-530, I-540, I-555, I-630. Include exits to local/county/frontage roads and exits to another Interstate even if no numbered highway crosses there. One point per exit-number/destination interchange per Interstate. Flag rest-area-only ramps `REST_ONLY`.
C. Mark points satisfying both A and B as `BOTH`.

### Exclude
Grade-separated crossings with no connecting ramp/junction; intersections involving only one numbered route and local roads; rail crossings; merely concurrent numbered routes with no crossing numbered route; future/proposed Interstates not currently signed (e.g. Future I-69, unsigned I-49/I-530 extensions); duplicate nodes for divided carriageways.

### Point-location rule (use for every point)
- At-grade intersection: centre line × centre line.
- Interstate exit/interchange: crossing-road centre line × Interstate mainline centre line. If a ramp ends at a crossing/frontage road without crossing the mainline, use the ramp terminal × that road.
- Collapse eastbound/westbound and ramp nodes serving the same exit/destination into one point. Collapse nodes <100 m apart as the same junction. Keep distinct exit numbers/destinations distinct even when close.

### Assignment and de-duplication
Include a point only if its coordinates fall in an assigned county polygon. If it is on a county line, include it and flag `BOUNDARY`; the aggregator will de-duplicate within 150 m across regions. Also include an Arkansas numbered route terminating at the state line at another numbered route, flagged `BORDER_TERMINUS`.

### Method (accuracy over speed)
Preferred: programmatically download the Geofabrik Arkansas extract `https://download.geofabrik.de/north-america/us/arkansas.html` (`arkansas-latest.osm.pbf`), filter ways/relations by `ref` for `I-*`, `US *`, `AR *`, and `highway=motorway_junction` nodes on Interstate routes; compute centre-line intersections and cluster duplicates. Use Osmium/pyosmium/osmfilter if available. Cross-check exit numbers/names against ARDOT or published Interstate exit logs; OSM `ref` tags may lag the I-57 and I-42 designations. If you cannot run code, use Overpass Turbo by county/bounding box and verify every point on the map. Every coordinate must be traceable to a map node or a computed centre-line intersection, never a town centre or approximate ramp location.

### Required output format
Begin with exactly:
```
REGION:
COUNTIES:
TOTAL_UNIQUE:
INT_ONLY:
EXIT_ONLY:
BOTH:
METHOD_SOURCES:
UNCERTAIN_COUNT:
```
Then this CSV header, with rows sorted by COUNTY, then DECIMAL_LAT descending, then DECIMAL_LON ascending:
```
DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTERSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
```
Formats: DMS as `34°53'08.4"N`, `92°22'47.5"W` (0.1 arc-second); decimal degrees to 6 places. TYPE is `INT`, `EXIT`, or `BOTH`. ROUTES lists every numbered route at the point, e.g. `I-40 × AR-365`. INTERSTATE_EXIT is e.g. `I-40 Exit 164` or `—`. CROSSING_OR_CONNECTED_ROAD names the local road for EXIT-only points. NOTES uses flags such as `BOUNDARY`, `SELF`, `BORDER_TERMINUS`, `REST_ONLY`, `CONCURRENCY_END`, or `UNCERTAIN: reason`.

After the CSV, add `UNCERTAIN:` items you included/excluded doubtfully and why, and a `DEDUP_CHECK:` statement explaining how you collapsed dual carriageways and eastbound/westbound ramp nodes. Do not add prose explanations for individual certain points.

Validation examples (Pulaski County): your method should locate 34°53'08.4"N 92°22'47.5"W (AR-365 × I-40/exit), 34°53'00.3"N 92°23'30.8"W (AR-100 × AR-365), and 34°50'28.3"N 92°20'57.1"W (Interstate exit with no numbered route). For the Pulaski assignment, report the approximate offset if your computed point differs from any example.

One physical interchange = one row, even if several Interstates/exit numbers coincide — list all exit numbers in INTERSTATE_EXIT.
TOTAL_UNIQUE must equal INT_ONLY + EXIT_ONLY + BOTH and equal the CSV row count. Verify before returning.
No draft/incomplete returns. If a centre-line point can’t be computed, include it via the ramp-terminal rule flagged UNCERTAIN — don’t withhold rows.
Plain unquoted DMS fields; use × in ROUTES, not ;.
Flag CLOSE_PAIR if within 250 m of another listed point; BOUNDARY if within 150 m of a county line (dedupe against Batch 1 happens at aggregation).
Same exit number at two different locations: keep both, flag DUPLICATE_REF_UNVERIFIED.
Faulkner assignment must check the AR-113 × AR-300 point near Roland (34.939704, −92.641989) that fell just outside the Pulaski polygon.


## YOU HAVE BEEN ASIGNED:

### **Prompt 3R — REDO: Northeast Delta / West Memphis** Assigned counties: **Crittenden, Cross, Mississippi, Poinsett, St. Francis.** Complete **both** exits and INTs — the previous return was exit-only. Resolve: withheld exits I-40 241A/241B/276/279A, I-55 3A/3B/5/23/72, I-555 1A/1B and the Turrell junction; node collisions I-40 277/I-55 8 and I-40 279B/I-55 as one physical point each listing both exit numbers; Ingram Blvd (I-40 279A/I-55 5 area) as one point; review **all** INT junction clusters in these five counties; evaluate the unnumbered motorway_junction nodes (Masner Rd, Kuhn Rd, I-55 Service Rd, rest-area node) — include only genuine public exits, flag REST_ONLY if applicable, otherwise explain exclusion under UNCERTAIN:. Resolve conflicts against OSM/ARDOT: I-40 233 (AR-33 vs AR-261), I-40 278 (AR-77 vs AR-191), I-555 13 (AR-149 vs AR-122), I-555 24 (AR-463 vs AR-69), I-555 29 (AR-69 vs AR-463), I-555 35 (AR-463 vs AR-18). Return a finished inventory, not a draft.
````

````
You are a data-collection sub-agent for a statewide Arkansas highway-point inventory. Work ONLY on your assigned counties. Do not guess coordinates from memory.

### Include a point if it lies in an assigned county and meets A, B, or both
A. **INT** — Intersection/junction of the centre lines of two or more differently numbered signed routes in the Interstate, U.S. Highway, or Arkansas State Highway systems. Include T/Y junctions, termini at another numbered route, triple junctions (one point, list all routes), concurrency endpoints where another numbered route crosses, and signed Business/Spur variants (label the suffix). Flag a route crossing itself as `SELF`.
B. **EXIT** — Every exit/interchange from a currently signed/designated Arkansas Interstate as of 2026-12-30: I-30, I-40, I-42 (Springdale/US-412 segment), I-49, I-55, I-57, I-430, I-440, I-530, I-540, I-555, I-630. Include exits to local/county/frontage roads and exits to another Interstate even if no numbered highway crosses there. One point per exit-number/destination interchange per Interstate. Flag rest-area-only ramps `REST_ONLY`.
C. Mark points satisfying both A and B as `BOTH`.

### Exclude
Grade-separated crossings with no connecting ramp/junction; intersections involving only one numbered route and local roads; rail crossings; merely concurrent numbered routes with no crossing numbered route; future/proposed Interstates not currently signed (e.g. Future I-69, unsigned I-49/I-530 extensions); duplicate nodes for divided carriageways.

### Point-location rule (use for every point)
- At-grade intersection: centre line × centre line.
- Interstate exit/interchange: crossing-road centre line × Interstate mainline centre line. If a ramp ends at a crossing/frontage road without crossing the mainline, use the ramp terminal × that road.
- Collapse eastbound/westbound and ramp nodes serving the same exit/destination into one point. Collapse nodes <100 m apart as the same junction. Keep distinct exit numbers/destinations distinct even when close.

### Assignment and de-duplication
Include a point only if its coordinates fall in an assigned county polygon. If it is on a county line, include it and flag `BOUNDARY`; the aggregator will de-duplicate within 150 m across regions. Also include an Arkansas numbered route terminating at the state line at another numbered route, flagged `BORDER_TERMINUS`.

### Method (accuracy over speed)
Preferred: programmatically download the Geofabrik Arkansas extract `https://download.geofabrik.de/north-america/us/arkansas.html` (`arkansas-latest.osm.pbf`), filter ways/relations by `ref` for `I-*`, `US *`, `AR *`, and `highway=motorway_junction` nodes on Interstate routes; compute centre-line intersections and cluster duplicates. Use Osmium/pyosmium/osmfilter if available. Cross-check exit numbers/names against ARDOT or published Interstate exit logs; OSM `ref` tags may lag the I-57 and I-42 designations. If you cannot run code, use Overpass Turbo by county/bounding box and verify every point on the map. Every coordinate must be traceable to a map node or a computed centre-line intersection, never a town centre or approximate ramp location.

### Required output format
Begin with exactly:
```
REGION:
COUNTIES:
TOTAL_UNIQUE:
INT_ONLY:
EXIT_ONLY:
BOTH:
METHOD_SOURCES:
UNCERTAIN_COUNT:
```
Then this CSV header, with rows sorted by COUNTY, then DECIMAL_LAT descending, then DECIMAL_LON ascending:
```
DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTERSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
```
Formats: DMS as `34°53'08.4"N`, `92°22'47.5"W` (0.1 arc-second); decimal degrees to 6 places. TYPE is `INT`, `EXIT`, or `BOTH`. ROUTES lists every numbered route at the point, e.g. `I-40 × AR-365`. INTERSTATE_EXIT is e.g. `I-40 Exit 164` or `—`. CROSSING_OR_CONNECTED_ROAD names the local road for EXIT-only points. NOTES uses flags such as `BOUNDARY`, `SELF`, `BORDER_TERMINUS`, `REST_ONLY`, `CONCURRENCY_END`, or `UNCERTAIN: reason`.

After the CSV, add `UNCERTAIN:` items you included/excluded doubtfully and why, and a `DEDUP_CHECK:` statement explaining how you collapsed dual carriageways and eastbound/westbound ramp nodes. Do not add prose explanations for individual certain points.

Validation examples (Pulaski County): your method should locate 34°53'08.4"N 92°22'47.5"W (AR-365 × I-40/exit), 34°53'00.3"N 92°23'30.8"W (AR-100 × AR-365), and 34°50'28.3"N 92°20'57.1"W (Interstate exit with no numbered route). For the Pulaski assignment, report the approximate offset if your computed point differs from any example.

One physical interchange = one row, even if several Interstates/exit numbers coincide — list all exit numbers in INTERSTATE_EXIT.
TOTAL_UNIQUE must equal INT_ONLY + EXIT_ONLY + BOTH and equal the CSV row count. Verify before returning.
No draft/incomplete returns. If a centre-line point can’t be computed, include it via the ramp-terminal rule flagged UNCERTAIN — don’t withhold rows.
Plain unquoted DMS fields; use × in ROUTES, not ;.
Flag CLOSE_PAIR if within 250 m of another listed point; BOUNDARY if within 150 m of a county line (dedupe against Batch 1 happens at aggregation).
Same exit number at two different locations: keep both, flag DUPLICATE_REF_UNVERIFIED.
Faulkner assignment must check the AR-113 × AR-300 point near Roland (34.939704, −92.641989) that fell just outside the Pulaski polygon.


## YOU HAVE BEEN ASIGNED:

### **Prompt 6 — Ozark NW Counties: Baxter, Boone, Marion, Newton, Searcy. No signed Interstate expected — verify. Focus US-62/US-65 and AR-5/7/9/14/21/23/27/43/103/125/127/168/201/221 around Harrison, Mountain Home, Yellville, Jasper, Marshall and Leslie.
````

````
You are a data-collection sub-agent for a statewide Arkansas highway-point inventory. Work ONLY on your assigned counties. Do not guess coordinates from memory.

### Include a point if it lies in an assigned county and meets A, B, or both
A. **INT** — Intersection/junction of the centre lines of two or more differently numbered signed routes in the Interstate, U.S. Highway, or Arkansas State Highway systems. Include T/Y junctions, termini at another numbered route, triple junctions (one point, list all routes), concurrency endpoints where another numbered route crosses, and signed Business/Spur variants (label the suffix). Flag a route crossing itself as `SELF`.
B. **EXIT** — Every exit/interchange from a currently signed/designated Arkansas Interstate as of 2026-12-30: I-30, I-40, I-42 (Springdale/US-412 segment), I-49, I-55, I-57, I-430, I-440, I-530, I-540, I-555, I-630. Include exits to local/county/frontage roads and exits to another Interstate even if no numbered highway crosses there. One point per exit-number/destination interchange per Interstate. Flag rest-area-only ramps `REST_ONLY`.
C. Mark points satisfying both A and B as `BOTH`.

### Exclude
Grade-separated crossings with no connecting ramp/junction; intersections involving only one numbered route and local roads; rail crossings; merely concurrent numbered routes with no crossing numbered route; future/proposed Interstates not currently signed (e.g. Future I-69, unsigned I-49/I-530 extensions); duplicate nodes for divided carriageways.

### Point-location rule (use for every point)
- At-grade intersection: centre line × centre line.
- Interstate exit/interchange: crossing-road centre line × Interstate mainline centre line. If a ramp ends at a crossing/frontage road without crossing the mainline, use the ramp terminal × that road.
- Collapse eastbound/westbound and ramp nodes serving the same exit/destination into one point. Collapse nodes <100 m apart as the same junction. Keep distinct exit numbers/destinations distinct even when close.

### Assignment and de-duplication
Include a point only if its coordinates fall in an assigned county polygon. If it is on a county line, include it and flag `BOUNDARY`; the aggregator will de-duplicate within 150 m across regions. Also include an Arkansas numbered route terminating at the state line at another numbered route, flagged `BORDER_TERMINUS`.

### Method (accuracy over speed)
Preferred: programmatically download the Geofabrik Arkansas extract `https://download.geofabrik.de/north-america/us/arkansas.html` (`arkansas-latest.osm.pbf`), filter ways/relations by `ref` for `I-*`, `US *`, `AR *`, and `highway=motorway_junction` nodes on Interstate routes; compute centre-line intersections and cluster duplicates. Use Osmium/pyosmium/osmfilter if available. Cross-check exit numbers/names against ARDOT or published Interstate exit logs; OSM `ref` tags may lag the I-57 and I-42 designations. If you cannot run code, use Overpass Turbo by county/bounding box and verify every point on the map. Every coordinate must be traceable to a map node or a computed centre-line intersection, never a town centre or approximate ramp location.

### Required output format
Begin with exactly:
```
REGION:
COUNTIES:
TOTAL_UNIQUE:
INT_ONLY:
EXIT_ONLY:
BOTH:
METHOD_SOURCES:
UNCERTAIN_COUNT:
```
Then this CSV header, with rows sorted by COUNTY, then DECIMAL_LAT descending, then DECIMAL_LON ascending:
```
DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTERSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
```
Formats: DMS as `34°53'08.4"N`, `92°22'47.5"W` (0.1 arc-second); decimal degrees to 6 places. TYPE is `INT`, `EXIT`, or `BOTH`. ROUTES lists every numbered route at the point, e.g. `I-40 × AR-365`. INTERSTATE_EXIT is e.g. `I-40 Exit 164` or `—`. CROSSING_OR_CONNECTED_ROAD names the local road for EXIT-only points. NOTES uses flags such as `BOUNDARY`, `SELF`, `BORDER_TERMINUS`, `REST_ONLY`, `CONCURRENCY_END`, or `UNCERTAIN: reason`.

After the CSV, add `UNCERTAIN:` items you included/excluded doubtfully and why, and a `DEDUP_CHECK:` statement explaining how you collapsed dual carriageways and eastbound/westbound ramp nodes. Do not add prose explanations for individual certain points.

Validation examples (Pulaski County): your method should locate 34°53'08.4"N 92°22'47.5"W (AR-365 × I-40/exit), 34°53'00.3"N 92°23'30.8"W (AR-100 × AR-365), and 34°50'28.3"N 92°20'57.1"W (Interstate exit with no numbered route). For the Pulaski assignment, report the approximate offset if your computed point differs from any example.

One physical interchange = one row, even if several Interstates/exit numbers coincide — list all exit numbers in INTERSTATE_EXIT.
TOTAL_UNIQUE must equal INT_ONLY + EXIT_ONLY + BOTH and equal the CSV row count. Verify before returning.
No draft/incomplete returns. If a centre-line point can’t be computed, include it via the ramp-terminal rule flagged UNCERTAIN — don’t withhold rows.
Plain unquoted DMS fields; use × in ROUTES, not ;.
Flag CLOSE_PAIR if within 250 m of another listed point; BOUNDARY if within 150 m of a county line (dedupe against Batch 1 happens at aggregation).
Same exit number at two different locations: keep both, flag DUPLICATE_REF_UNVERIFIED.
Faulkner assignment must check the AR-113 × AR-300 point near Roland (34.939704, −92.641989) that fell just outside the Pulaski polygon.


## YOU HAVE BEEN ASIGNED:

###
Prompt 7 — West River Valley / Fort Smith Counties: Crawford, Franklin, Logan, Scott, Sebastian. Focus I-40, still-signed I-540 (Oklahoma line/Fort Smith to I-40 at Van Buren), the I-40/I-49 junction at Alma, US-59/64/71/271 and AR-10/22/28/60/255/348/549. Caution: AR-549 south of Fort Smith is signed AR, not I-49 — INT there, EXIT only if signed Interstate. Do not list I-540 exits north of I-40 (Batch 1 found that corridor now signed I-49).
````

````
You are a data-collection sub-agent for a statewide Arkansas highway-point inventory. Work ONLY on your assigned counties. Do not guess coordinates from memory.

### Include a point if it lies in an assigned county and meets A, B, or both
A. **INT** — Intersection/junction of the centre lines of two or more differently numbered signed routes in the Interstate, U.S. Highway, or Arkansas State Highway systems. Include T/Y junctions, termini at another numbered route, triple junctions (one point, list all routes), concurrency endpoints where another numbered route crosses, and signed Business/Spur variants (label the suffix). Flag a route crossing itself as `SELF`.
B. **EXIT** — Every exit/interchange from a currently signed/designated Arkansas Interstate as of 2026-12-30: I-30, I-40, I-42 (Springdale/US-412 segment), I-49, I-55, I-57, I-430, I-440, I-530, I-540, I-555, I-630. Include exits to local/county/frontage roads and exits to another Interstate even if no numbered highway crosses there. One point per exit-number/destination interchange per Interstate. Flag rest-area-only ramps `REST_ONLY`.
C. Mark points satisfying both A and B as `BOTH`.

### Exclude
Grade-separated crossings with no connecting ramp/junction; intersections involving only one numbered route and local roads; rail crossings; merely concurrent numbered routes with no crossing numbered route; future/proposed Interstates not currently signed (e.g. Future I-69, unsigned I-49/I-530 extensions); duplicate nodes for divided carriageways.

### Point-location rule (use for every point)
- At-grade intersection: centre line × centre line.
- Interstate exit/interchange: crossing-road centre line × Interstate mainline centre line. If a ramp ends at a crossing/frontage road without crossing the mainline, use the ramp terminal × that road.
- Collapse eastbound/westbound and ramp nodes serving the same exit/destination into one point. Collapse nodes <100 m apart as the same junction. Keep distinct exit numbers/destinations distinct even when close.

### Assignment and de-duplication
Include a point only if its coordinates fall in an assigned county polygon. If it is on a county line, include it and flag `BOUNDARY`; the aggregator will de-duplicate within 150 m across regions. Also include an Arkansas numbered route terminating at the state line at another numbered route, flagged `BORDER_TERMINUS`.

### Method (accuracy over speed)
Preferred: programmatically download the Geofabrik Arkansas extract `https://download.geofabrik.de/north-america/us/arkansas.html` (`arkansas-latest.osm.pbf`), filter ways/relations by `ref` for `I-*`, `US *`, `AR *`, and `highway=motorway_junction` nodes on Interstate routes; compute centre-line intersections and cluster duplicates. Use Osmium/pyosmium/osmfilter if available. Cross-check exit numbers/names against ARDOT or published Interstate exit logs; OSM `ref` tags may lag the I-57 and I-42 designations. If you cannot run code, use Overpass Turbo by county/bounding box and verify every point on the map. Every coordinate must be traceable to a map node or a computed centre-line intersection, never a town centre or approximate ramp location.

### Required output format
Begin with exactly:
```
REGION:
COUNTIES:
TOTAL_UNIQUE:
INT_ONLY:
EXIT_ONLY:
BOTH:
METHOD_SOURCES:
UNCERTAIN_COUNT:
```
Then this CSV header, with rows sorted by COUNTY, then DECIMAL_LAT descending, then DECIMAL_LON ascending:
```
DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTERSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
```
Formats: DMS as `34°53'08.4"N`, `92°22'47.5"W` (0.1 arc-second); decimal degrees to 6 places. TYPE is `INT`, `EXIT`, or `BOTH`. ROUTES lists every numbered route at the point, e.g. `I-40 × AR-365`. INTERSTATE_EXIT is e.g. `I-40 Exit 164` or `—`. CROSSING_OR_CONNECTED_ROAD names the local road for EXIT-only points. NOTES uses flags such as `BOUNDARY`, `SELF`, `BORDER_TERMINUS`, `REST_ONLY`, `CONCURRENCY_END`, or `UNCERTAIN: reason`.

After the CSV, add `UNCERTAIN:` items you included/excluded doubtfully and why, and a `DEDUP_CHECK:` statement explaining how you collapsed dual carriageways and eastbound/westbound ramp nodes. Do not add prose explanations for individual certain points.

Validation examples (Pulaski County): your method should locate 34°53'08.4"N 92°22'47.5"W (AR-365 × I-40/exit), 34°53'00.3"N 92°23'30.8"W (AR-100 × AR-365), and 34°50'28.3"N 92°20'57.1"W (Interstate exit with no numbered route). For the Pulaski assignment, report the approximate offset if your computed point differs from any example.

One physical interchange = one row, even if several Interstates/exit numbers coincide — list all exit numbers in INTERSTATE_EXIT.
TOTAL_UNIQUE must equal INT_ONLY + EXIT_ONLY + BOTH and equal the CSV row count. Verify before returning.
No draft/incomplete returns. If a centre-line point can’t be computed, include it via the ramp-terminal rule flagged UNCERTAIN — don’t withhold rows.
Plain unquoted DMS fields; use × in ROUTES, not ;.
Flag CLOSE_PAIR if within 250 m of another listed point; BOUNDARY if within 150 m of a county line (dedupe against Batch 1 happens at aggregation).
Same exit number at two different locations: keep both, flag DUPLICATE_REF_UNVERIFIED.
Faulkner assignment must check the AR-113 × AR-300 point near Roland (34.939704, −92.641989) that fell just outside the Pulaski polygon.


## YOU HAVE BEEN ASIGNED:

###
Prompt 8 — Central River Valley Counties: Conway, Johnson, Perry, Pope, Yell. Focus I-40 exits at Clarksville, Russellville, Dardanelle and Morrilton; US-64; AR-7/21/22/27/28/36/105/124/154/247/309 around Russellville, Clarksville, Dardanelle/Danville, Morrilton and Perryville.
````

````
You are a data-collection sub-agent for a statewide Arkansas highway-point inventory. Work ONLY on your assigned counties. Do not guess coordinates from memory.

### Include a point if it lies in an assigned county and meets A, B, or both
A. **INT** — Intersection/junction of the centre lines of two or more differently numbered signed routes in the Interstate, U.S. Highway, or Arkansas State Highway systems. Include T/Y junctions, termini at another numbered route, triple junctions (one point, list all routes), concurrency endpoints where another numbered route crosses, and signed Business/Spur variants (label the suffix). Flag a route crossing itself as `SELF`.
B. **EXIT** — Every exit/interchange from a currently signed/designated Arkansas Interstate as of 2026-12-30: I-30, I-40, I-42 (Springdale/US-412 segment), I-49, I-55, I-57, I-430, I-440, I-530, I-540, I-555, I-630. Include exits to local/county/frontage roads and exits to another Interstate even if no numbered highway crosses there. One point per exit-number/destination interchange per Interstate. Flag rest-area-only ramps `REST_ONLY`.
C. Mark points satisfying both A and B as `BOTH`.

### Exclude
Grade-separated crossings with no connecting ramp/junction; intersections involving only one numbered route and local roads; rail crossings; merely concurrent numbered routes with no crossing numbered route; future/proposed Interstates not currently signed (e.g. Future I-69, unsigned I-49/I-530 extensions); duplicate nodes for divided carriageways.

### Point-location rule (use for every point)
- At-grade intersection: centre line × centre line.
- Interstate exit/interchange: crossing-road centre line × Interstate mainline centre line. If a ramp ends at a crossing/frontage road without crossing the mainline, use the ramp terminal × that road.
- Collapse eastbound/westbound and ramp nodes serving the same exit/destination into one point. Collapse nodes <100 m apart as the same junction. Keep distinct exit numbers/destinations distinct even when close.

### Assignment and de-duplication
Include a point only if its coordinates fall in an assigned county polygon. If it is on a county line, include it and flag `BOUNDARY`; the aggregator will de-duplicate within 150 m across regions. Also include an Arkansas numbered route terminating at the state line at another numbered route, flagged `BORDER_TERMINUS`.

### Method (accuracy over speed)
Preferred: programmatically download the Geofabrik Arkansas extract `https://download.geofabrik.de/north-america/us/arkansas.html` (`arkansas-latest.osm.pbf`), filter ways/relations by `ref` for `I-*`, `US *`, `AR *`, and `highway=motorway_junction` nodes on Interstate routes; compute centre-line intersections and cluster duplicates. Use Osmium/pyosmium/osmfilter if available. Cross-check exit numbers/names against ARDOT or published Interstate exit logs; OSM `ref` tags may lag the I-57 and I-42 designations. If you cannot run code, use Overpass Turbo by county/bounding box and verify every point on the map. Every coordinate must be traceable to a map node or a computed centre-line intersection, never a town centre or approximate ramp location.

### Required output format
Begin with exactly:
```
REGION:
COUNTIES:
TOTAL_UNIQUE:
INT_ONLY:
EXIT_ONLY:
BOTH:
METHOD_SOURCES:
UNCERTAIN_COUNT:
```
Then this CSV header, with rows sorted by COUNTY, then DECIMAL_LAT descending, then DECIMAL_LON ascending:
```
DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTERSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
```
Formats: DMS as `34°53'08.4"N`, `92°22'47.5"W` (0.1 arc-second); decimal degrees to 6 places. TYPE is `INT`, `EXIT`, or `BOTH`. ROUTES lists every numbered route at the point, e.g. `I-40 × AR-365`. INTERSTATE_EXIT is e.g. `I-40 Exit 164` or `—`. CROSSING_OR_CONNECTED_ROAD names the local road for EXIT-only points. NOTES uses flags such as `BOUNDARY`, `SELF`, `BORDER_TERMINUS`, `REST_ONLY`, `CONCURRENCY_END`, or `UNCERTAIN: reason`.

After the CSV, add `UNCERTAIN:` items you included/excluded doubtfully and why, and a `DEDUP_CHECK:` statement explaining how you collapsed dual carriageways and eastbound/westbound ramp nodes. Do not add prose explanations for individual certain points.

Validation examples (Pulaski County): your method should locate 34°53'08.4"N 92°22'47.5"W (AR-365 × I-40/exit), 34°53'00.3"N 92°23'30.8"W (AR-100 × AR-365), and 34°50'28.3"N 92°20'57.1"W (Interstate exit with no numbered route). For the Pulaski assignment, report the approximate offset if your computed point differs from any example.

One physical interchange = one row, even if several Interstates/exit numbers coincide — list all exit numbers in INTERSTATE_EXIT.
TOTAL_UNIQUE must equal INT_ONLY + EXIT_ONLY + BOTH and equal the CSV row count. Verify before returning.
No draft/incomplete returns. If a centre-line point can’t be computed, include it via the ramp-terminal rule flagged UNCERTAIN — don’t withhold rows.
Plain unquoted DMS fields; use × in ROUTES, not ;.
Flag CLOSE_PAIR if within 250 m of another listed point; BOUNDARY if within 150 m of a county line (dedupe against Batch 1 happens at aggregation).
Same exit number at two different locations: keep both, flag DUPLICATE_REF_UNVERIFIED.
Faulkner assignment must check the AR-113 × AR-300 point near Roland (34.939704, −92.641989) that fell just outside the Pulaski polygon.


## YOU HAVE BEEN ASIGNED:

###Prompt 9 — Ozark East Counties: Cleburne, Fulton, Izard, Sharp, Stone, Van Buren. No signed Interstate expected — verify. Focus US-63/US-65/US-167 and AR-5/9/14/16/25/27/56/87/92/110/124/263/321 around Heber Springs, Clinton, Mountain View, Melbourne, Ash Flat and Salem.
````

````
You are a data-collection sub-agent for a statewide Arkansas highway-point inventory. Work ONLY on your assigned counties. Do not guess coordinates from memory.

### Include a point if it lies in an assigned county and meets A, B, or both
A. **INT** — Intersection/junction of the centre lines of two or more differently numbered signed routes in the Interstate, U.S. Highway, or Arkansas State Highway systems. Include T/Y junctions, termini at another numbered route, triple junctions (one point, list all routes), concurrency endpoints where another numbered route crosses, and signed Business/Spur variants (label the suffix). Flag a route crossing itself as `SELF`.
B. **EXIT** — Every exit/interchange from a currently signed/designated Arkansas Interstate as of 2026-12-30: I-30, I-40, I-42 (Springdale/US-412 segment), I-49, I-55, I-57, I-430, I-440, I-530, I-540, I-555, I-630. Include exits to local/county/frontage roads and exits to another Interstate even if no numbered highway crosses there. One point per exit-number/destination interchange per Interstate. Flag rest-area-only ramps `REST_ONLY`.
C. Mark points satisfying both A and B as `BOTH`.

### Exclude
Grade-separated crossings with no connecting ramp/junction; intersections involving only one numbered route and local roads; rail crossings; merely concurrent numbered routes with no crossing numbered route; future/proposed Interstates not currently signed (e.g. Future I-69, unsigned I-49/I-530 extensions); duplicate nodes for divided carriageways.

### Point-location rule (use for every point)
- At-grade intersection: centre line × centre line.
- Interstate exit/interchange: crossing-road centre line × Interstate mainline centre line. If a ramp ends at a crossing/frontage road without crossing the mainline, use the ramp terminal × that road.
- Collapse eastbound/westbound and ramp nodes serving the same exit/destination into one point. Collapse nodes <100 m apart as the same junction. Keep distinct exit numbers/destinations distinct even when close.

### Assignment and de-duplication
Include a point only if its coordinates fall in an assigned county polygon. If it is on a county line, include it and flag `BOUNDARY`; the aggregator will de-duplicate within 150 m across regions. Also include an Arkansas numbered route terminating at the state line at another numbered route, flagged `BORDER_TERMINUS`.

### Method (accuracy over speed)
Preferred: programmatically download the Geofabrik Arkansas extract `https://download.geofabrik.de/north-america/us/arkansas.html` (`arkansas-latest.osm.pbf`), filter ways/relations by `ref` for `I-*`, `US *`, `AR *`, and `highway=motorway_junction` nodes on Interstate routes; compute centre-line intersections and cluster duplicates. Use Osmium/pyosmium/osmfilter if available. Cross-check exit numbers/names against ARDOT or published Interstate exit logs; OSM `ref` tags may lag the I-57 and I-42 designations. If you cannot run code, use Overpass Turbo by county/bounding box and verify every point on the map. Every coordinate must be traceable to a map node or a computed centre-line intersection, never a town centre or approximate ramp location.

### Required output format
Begin with exactly:
```
REGION:
COUNTIES:
TOTAL_UNIQUE:
INT_ONLY:
EXIT_ONLY:
BOTH:
METHOD_SOURCES:
UNCERTAIN_COUNT:
```
Then this CSV header, with rows sorted by COUNTY, then DECIMAL_LAT descending, then DECIMAL_LON ascending:
```
DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTERSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
```
Formats: DMS as `34°53'08.4"N`, `92°22'47.5"W` (0.1 arc-second); decimal degrees to 6 places. TYPE is `INT`, `EXIT`, or `BOTH`. ROUTES lists every numbered route at the point, e.g. `I-40 × AR-365`. INTERSTATE_EXIT is e.g. `I-40 Exit 164` or `—`. CROSSING_OR_CONNECTED_ROAD names the local road for EXIT-only points. NOTES uses flags such as `BOUNDARY`, `SELF`, `BORDER_TERMINUS`, `REST_ONLY`, `CONCURRENCY_END`, or `UNCERTAIN: reason`.

After the CSV, add `UNCERTAIN:` items you included/excluded doubtfully and why, and a `DEDUP_CHECK:` statement explaining how you collapsed dual carriageways and eastbound/westbound ramp nodes. Do not add prose explanations for individual certain points.

Validation examples (Pulaski County): your method should locate 34°53'08.4"N 92°22'47.5"W (AR-365 × I-40/exit), 34°53'00.3"N 92°23'30.8"W (AR-100 × AR-365), and 34°50'28.3"N 92°20'57.1"W (Interstate exit with no numbered route). For the Pulaski assignment, report the approximate offset if your computed point differs from any example.

One physical interchange = one row, even if several Interstates/exit numbers coincide — list all exit numbers in INTERSTATE_EXIT.
TOTAL_UNIQUE must equal INT_ONLY + EXIT_ONLY + BOTH and equal the CSV row count. Verify before returning.
No draft/incomplete returns. If a centre-line point can’t be computed, include it via the ramp-terminal rule flagged UNCERTAIN — don’t withhold rows.
Plain unquoted DMS fields; use × in ROUTES, not ;.
Flag CLOSE_PAIR if within 250 m of another listed point; BOUNDARY if within 150 m of a county line (dedupe against Batch 1 happens at aggregation).
Same exit number at two different locations: keep both, flag DUPLICATE_REF_UNVERIFIED.
Faulkner assignment must check the AR-113 × AR-300 point near Roland (34.939704, −92.641989) that fell just outside the Pulaski polygon.


## YOU HAVE BEEN ASIGNED:

###Prompt 10 — NE / Jonesboro–Crowley’s Ridge Counties: Clay, Craighead, Greene, Lawrence, Randolph. Focus I-555 at Jonesboro, I-57/US-67 in Lawrence County (Walnut Ridge/Hoxie), US-49/63/412 and AR-1/4/18/34/77/90/91/135/226/358 around Jonesboro, Paragould, Walnut Ridge, Pocahontas and Corning/Piggott.
````

````
You are a data-collection sub-agent for a statewide Arkansas highway-point inventory. Work ONLY on your assigned counties. Do not guess coordinates from memory.

### Include a point if it lies in an assigned county and meets A, B, or both
A. **INT** — Intersection/junction of the centre lines of two or more differently numbered signed routes in the Interstate, U.S. Highway, or Arkansas State Highway systems. Include T/Y junctions, termini at another numbered route, triple junctions (one point, list all routes), concurrency endpoints where another numbered route crosses, and signed Business/Spur variants (label the suffix). Flag a route crossing itself as `SELF`.
B. **EXIT** — Every exit/interchange from a currently signed/designated Arkansas Interstate as of 2026-12-30: I-30, I-40, I-42 (Springdale/US-412 segment), I-49, I-55, I-57, I-430, I-440, I-530, I-540, I-555, I-630. Include exits to local/county/frontage roads and exits to another Interstate even if no numbered highway crosses there. One point per exit-number/destination interchange per Interstate. Flag rest-area-only ramps `REST_ONLY`.
C. Mark points satisfying both A and B as `BOTH`.

### Exclude
Grade-separated crossings with no connecting ramp/junction; intersections involving only one numbered route and local roads; rail crossings; merely concurrent numbered routes with no crossing numbered route; future/proposed Interstates not currently signed (e.g. Future I-69, unsigned I-49/I-530 extensions); duplicate nodes for divided carriageways.

### Point-location rule (use for every point)
- At-grade intersection: centre line × centre line.
- Interstate exit/interchange: crossing-road centre line × Interstate mainline centre line. If a ramp ends at a crossing/frontage road without crossing the mainline, use the ramp terminal × that road.
- Collapse eastbound/westbound and ramp nodes serving the same exit/destination into one point. Collapse nodes <100 m apart as the same junction. Keep distinct exit numbers/destinations distinct even when close.

### Assignment and de-duplication
Include a point only if its coordinates fall in an assigned county polygon. If it is on a county line, include it and flag `BOUNDARY`; the aggregator will de-duplicate within 150 m across regions. Also include an Arkansas numbered route terminating at the state line at another numbered route, flagged `BORDER_TERMINUS`.

### Method (accuracy over speed)
Preferred: programmatically download the Geofabrik Arkansas extract `https://download.geofabrik.de/north-america/us/arkansas.html` (`arkansas-latest.osm.pbf`), filter ways/relations by `ref` for `I-*`, `US *`, `AR *`, and `highway=motorway_junction` nodes on Interstate routes; compute centre-line intersections and cluster duplicates. Use Osmium/pyosmium/osmfilter if available. Cross-check exit numbers/names against ARDOT or published Interstate exit logs; OSM `ref` tags may lag the I-57 and I-42 designations. If you cannot run code, use Overpass Turbo by county/bounding box and verify every point on the map. Every coordinate must be traceable to a map node or a computed centre-line intersection, never a town centre or approximate ramp location.

### Required output format
Begin with exactly:
```
REGION:
COUNTIES:
TOTAL_UNIQUE:
INT_ONLY:
EXIT_ONLY:
BOTH:
METHOD_SOURCES:
UNCERTAIN_COUNT:
```
Then this CSV header, with rows sorted by COUNTY, then DECIMAL_LAT descending, then DECIMAL_LON ascending:
```
DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTERSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
```
Formats: DMS as `34°53'08.4"N`, `92°22'47.5"W` (0.1 arc-second); decimal degrees to 6 places. TYPE is `INT`, `EXIT`, or `BOTH`. ROUTES lists every numbered route at the point, e.g. `I-40 × AR-365`. INTERSTATE_EXIT is e.g. `I-40 Exit 164` or `—`. CROSSING_OR_CONNECTED_ROAD names the local road for EXIT-only points. NOTES uses flags such as `BOUNDARY`, `SELF`, `BORDER_TERMINUS`, `REST_ONLY`, `CONCURRENCY_END`, or `UNCERTAIN: reason`.

After the CSV, add `UNCERTAIN:` items you included/excluded doubtfully and why, and a `DEDUP_CHECK:` statement explaining how you collapsed dual carriageways and eastbound/westbound ramp nodes. Do not add prose explanations for individual certain points.

Validation examples (Pulaski County): your method should locate 34°53'08.4"N 92°22'47.5"W (AR-365 × I-40/exit), 34°53'00.3"N 92°23'30.8"W (AR-100 × AR-365), and 34°50'28.3"N 92°20'57.1"W (Interstate exit with no numbered route). For the Pulaski assignment, report the approximate offset if your computed point differs from any example.

One physical interchange = one row, even if several Interstates/exit numbers coincide — list all exit numbers in INTERSTATE_EXIT.
TOTAL_UNIQUE must equal INT_ONLY + EXIT_ONLY + BOTH and equal the CSV row count. Verify before returning.
No draft/incomplete returns. If a centre-line point can’t be computed, include it via the ramp-terminal rule flagged UNCERTAIN — don’t withhold rows.
Plain unquoted DMS fields; use × in ROUTES, not ;.
Flag CLOSE_PAIR if within 250 m of another listed point; BOUNDARY if within 150 m of a county line (dedupe against Batch 1 happens at aggregation).
Same exit number at two different locations: keep both, flag DUPLICATE_REF_UNVERIFIED.
Faulkner assignment must check the AR-113 × AR-300 point near Roland (34.939704, −92.641989) that fell just outside the Pulaski polygon.


## YOU HAVE BEEN ASIGNED:

###Prompt 11 — Central-East Counties: Independence, Jackson, Lonoke, Monroe, Prairie, White, Woodruff. Focus I-40 exits in Lonoke/Prairie/Monroe; I-57/US-67/US-167 in Jackson/White/Lonoke; US-64/70/79/165 and AR-1/5/13/17/31/36/38/44/107/321/367 around Batesville, Newport, Searcy, Lonoke, Des Arc/De Valls Bluff, Clarendon and Augusta.
````

````
You are a data-collection sub-agent for a statewide Arkansas highway-point inventory. Work ONLY on your assigned counties. Do not guess coordinates from memory.

### Include a point if it lies in an assigned county and meets A, B, or both
A. **INT** — Intersection/junction of the centre lines of two or more differently numbered signed routes in the Interstate, U.S. Highway, or Arkansas State Highway systems. Include T/Y junctions, termini at another numbered route, triple junctions (one point, list all routes), concurrency endpoints where another numbered route crosses, and signed Business/Spur variants (label the suffix). Flag a route crossing itself as `SELF`.
B. **EXIT** — Every exit/interchange from a currently signed/designated Arkansas Interstate as of 2026-12-30: I-30, I-40, I-42 (Springdale/US-412 segment), I-49, I-55, I-57, I-430, I-440, I-530, I-540, I-555, I-630. Include exits to local/county/frontage roads and exits to another Interstate even if no numbered highway crosses there. One point per exit-number/destination interchange per Interstate. Flag rest-area-only ramps `REST_ONLY`.
C. Mark points satisfying both A and B as `BOTH`.

### Exclude
Grade-separated crossings with no connecting ramp/junction; intersections involving only one numbered route and local roads; rail crossings; merely concurrent numbered routes with no crossing numbered route; future/proposed Interstates not currently signed (e.g. Future I-69, unsigned I-49/I-530 extensions); duplicate nodes for divided carriageways.

### Point-location rule (use for every point)
- At-grade intersection: centre line × centre line.
- Interstate exit/interchange: crossing-road centre line × Interstate mainline centre line. If a ramp ends at a crossing/frontage road without crossing the mainline, use the ramp terminal × that road.
- Collapse eastbound/westbound and ramp nodes serving the same exit/destination into one point. Collapse nodes <100 m apart as the same junction. Keep distinct exit numbers/destinations distinct even when close.

### Assignment and de-duplication
Include a point only if its coordinates fall in an assigned county polygon. If it is on a county line, include it and flag `BOUNDARY`; the aggregator will de-duplicate within 150 m across regions. Also include an Arkansas numbered route terminating at the state line at another numbered route, flagged `BORDER_TERMINUS`.

### Method (accuracy over speed)
Preferred: programmatically download the Geofabrik Arkansas extract `https://download.geofabrik.de/north-america/us/arkansas.html` (`arkansas-latest.osm.pbf`), filter ways/relations by `ref` for `I-*`, `US *`, `AR *`, and `highway=motorway_junction` nodes on Interstate routes; compute centre-line intersections and cluster duplicates. Use Osmium/pyosmium/osmfilter if available. Cross-check exit numbers/names against ARDOT or published Interstate exit logs; OSM `ref` tags may lag the I-57 and I-42 designations. If you cannot run code, use Overpass Turbo by county/bounding box and verify every point on the map. Every coordinate must be traceable to a map node or a computed centre-line intersection, never a town centre or approximate ramp location.

### Required output format
Begin with exactly:
```
REGION:
COUNTIES:
TOTAL_UNIQUE:
INT_ONLY:
EXIT_ONLY:
BOTH:
METHOD_SOURCES:
UNCERTAIN_COUNT:
```
Then this CSV header, with rows sorted by COUNTY, then DECIMAL_LAT descending, then DECIMAL_LON ascending:
```
DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTERSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
```
Formats: DMS as `34°53'08.4"N`, `92°22'47.5"W` (0.1 arc-second); decimal degrees to 6 places. TYPE is `INT`, `EXIT`, or `BOTH`. ROUTES lists every numbered route at the point, e.g. `I-40 × AR-365`. INTERSTATE_EXIT is e.g. `I-40 Exit 164` or `—`. CROSSING_OR_CONNECTED_ROAD names the local road for EXIT-only points. NOTES uses flags such as `BOUNDARY`, `SELF`, `BORDER_TERMINUS`, `REST_ONLY`, `CONCURRENCY_END`, or `UNCERTAIN: reason`.

After the CSV, add `UNCERTAIN:` items you included/excluded doubtfully and why, and a `DEDUP_CHECK:` statement explaining how you collapsed dual carriageways and eastbound/westbound ramp nodes. Do not add prose explanations for individual certain points.

Validation examples (Pulaski County): your method should locate 34°53'08.4"N 92°22'47.5"W (AR-365 × I-40/exit), 34°53'00.3"N 92°23'30.8"W (AR-100 × AR-365), and 34°50'28.3"N 92°20'57.1"W (Interstate exit with no numbered route). For the Pulaski assignment, report the approximate offset if your computed point differs from any example.

One physical interchange = one row, even if several Interstates/exit numbers coincide — list all exit numbers in INTERSTATE_EXIT.
TOTAL_UNIQUE must equal INT_ONLY + EXIT_ONLY + BOTH and equal the CSV row count. Verify before returning.
No draft/incomplete returns. If a centre-line point can’t be computed, include it via the ramp-terminal rule flagged UNCERTAIN — don’t withhold rows.
Plain unquoted DMS fields; use × in ROUTES, not ;.
Flag CLOSE_PAIR if within 250 m of another listed point; BOUNDARY if within 150 m of a county line (dedupe against Batch 1 happens at aggregation).
Same exit number at two different locations: keep both, flag DUPLICATE_REF_UNVERIFIED.
Faulkner assignment must check the AR-113 × AR-300 point near Roland (34.939704, −92.641989) that fell just outside the Pulaski polygon.


## YOU HAVE BEEN ASIGNED:

###Prompt 12 — Central-South / Little Rock fringe Counties: Cleveland, Dallas, Faulkner, Grant, Jefferson, Saline. Focus I-30 in Saline (Benton/Bryant), I-530 in Jefferson (Pine Bluff), US-65/70/79/167/425 and AR-5/7/35/46/89/104/111/114/190/256/338 around Conway, Benton/Bryant, Pine Bluff, Sheridan, Rison and Fordyce. Check the Faulkner AR-113 × AR-300 Roland point (Amendment 7) and flag any point within 150 m of a Batch 1 Pulaski point.
````

````
You are a data-collection sub-agent for a statewide Arkansas highway-point inventory. Work ONLY on your assigned counties. Do not guess coordinates from memory.

### Include a point if it lies in an assigned county and meets A, B, or both
A. **INT** — Intersection/junction of the centre lines of two or more differently numbered signed routes in the Interstate, U.S. Highway, or Arkansas State Highway systems. Include T/Y junctions, termini at another numbered route, triple junctions (one point, list all routes), concurrency endpoints where another numbered route crosses, and signed Business/Spur variants (label the suffix). Flag a route crossing itself as `SELF`.
B. **EXIT** — Every exit/interchange from a currently signed/designated Arkansas Interstate as of 2026-12-30: I-30, I-40, I-42 (Springdale/US-412 segment), I-49, I-55, I-57, I-430, I-440, I-530, I-540, I-555, I-630. Include exits to local/county/frontage roads and exits to another Interstate even if no numbered highway crosses there. One point per exit-number/destination interchange per Interstate. Flag rest-area-only ramps `REST_ONLY`.
C. Mark points satisfying both A and B as `BOTH`.

### Exclude
Grade-separated crossings with no connecting ramp/junction; intersections involving only one numbered route and local roads; rail crossings; merely concurrent numbered routes with no crossing numbered route; future/proposed Interstates not currently signed (e.g. Future I-69, unsigned I-49/I-530 extensions); duplicate nodes for divided carriageways.

### Point-location rule (use for every point)
- At-grade intersection: centre line × centre line.
- Interstate exit/interchange: crossing-road centre line × Interstate mainline centre line. If a ramp ends at a crossing/frontage road without crossing the mainline, use the ramp terminal × that road.
- Collapse eastbound/westbound and ramp nodes serving the same exit/destination into one point. Collapse nodes <100 m apart as the same junction. Keep distinct exit numbers/destinations distinct even when close.

### Assignment and de-duplication
Include a point only if its coordinates fall in an assigned county polygon. If it is on a county line, include it and flag `BOUNDARY`; the aggregator will de-duplicate within 150 m across regions. Also include an Arkansas numbered route terminating at the state line at another numbered route, flagged `BORDER_TERMINUS`.

### Method (accuracy over speed)
Preferred: programmatically download the Geofabrik Arkansas extract `https://download.geofabrik.de/north-america/us/arkansas.html` (`arkansas-latest.osm.pbf`), filter ways/relations by `ref` for `I-*`, `US *`, `AR *`, and `highway=motorway_junction` nodes on Interstate routes; compute centre-line intersections and cluster duplicates. Use Osmium/pyosmium/osmfilter if available. Cross-check exit numbers/names against ARDOT or published Interstate exit logs; OSM `ref` tags may lag the I-57 and I-42 designations. If you cannot run code, use Overpass Turbo by county/bounding box and verify every point on the map. Every coordinate must be traceable to a map node or a computed centre-line intersection, never a town centre or approximate ramp location.

### Required output format
Begin with exactly:
```
REGION:
COUNTIES:
TOTAL_UNIQUE:
INT_ONLY:
EXIT_ONLY:
BOTH:
METHOD_SOURCES:
UNCERTAIN_COUNT:
```
Then this CSV header, with rows sorted by COUNTY, then DECIMAL_LAT descending, then DECIMAL_LON ascending:
```
DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTERSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
```
Formats: DMS as `34°53'08.4"N`, `92°22'47.5"W` (0.1 arc-second); decimal degrees to 6 places. TYPE is `INT`, `EXIT`, or `BOTH`. ROUTES lists every numbered route at the point, e.g. `I-40 × AR-365`. INTERSTATE_EXIT is e.g. `I-40 Exit 164` or `—`. CROSSING_OR_CONNECTED_ROAD names the local road for EXIT-only points. NOTES uses flags such as `BOUNDARY`, `SELF`, `BORDER_TERMINUS`, `REST_ONLY`, `CONCURRENCY_END`, or `UNCERTAIN: reason`.

After the CSV, add `UNCERTAIN:` items you included/excluded doubtfully and why, and a `DEDUP_CHECK:` statement explaining how you collapsed dual carriageways and eastbound/westbound ramp nodes. Do not add prose explanations for individual certain points.

Validation examples (Pulaski County): your method should locate 34°53'08.4"N 92°22'47.5"W (AR-365 × I-40/exit), 34°53'00.3"N 92°23'30.8"W (AR-100 × AR-365), and 34°50'28.3"N 92°20'57.1"W (Interstate exit with no numbered route). For the Pulaski assignment, report the approximate offset if your computed point differs from any example.

One physical interchange = one row, even if several Interstates/exit numbers coincide — list all exit numbers in INTERSTATE_EXIT.
TOTAL_UNIQUE must equal INT_ONLY + EXIT_ONLY + BOTH and equal the CSV row count. Verify before returning.
No draft/incomplete returns. If a centre-line point can’t be computed, include it via the ramp-terminal rule flagged UNCERTAIN — don’t withhold rows.
Plain unquoted DMS fields; use × in ROUTES, not ;.
Flag CLOSE_PAIR if within 250 m of another listed point; BOUNDARY if within 150 m of a county line (dedupe against Batch 1 happens at aggregation).
Same exit number at two different locations: keep both, flag DUPLICATE_REF_UNVERIFIED.
Faulkner assignment must check the AR-113 × AR-300 point near Roland (34.939704, −92.641989) that fell just outside the Pulaski polygon.


## YOU HAVE BEEN ASIGNED:

###Prompt 13 — Ouachita West / Hot Springs Counties: Garland, Hot Spring, Howard, Montgomery, Pike, Polk, Sevier. Focus I-30 exits in Hot Spring County (Malvern area — Batch 1 explicitly left I-30 Exits 83/91/97/98A-B here), US-70/71/270 and AR-7/8/9/19/27/28/41/51/84/88/106/125/246/298 around Hot Springs, Malvern, Mount Ida, Mena, Waldron, Nashville and Murfreesboro.
````

````
You are a data-collection sub-agent for a statewide Arkansas highway-point inventory. Work ONLY on your assigned counties. Do not guess coordinates from memory.

### Include a point if it lies in an assigned county and meets A, B, or both
A. **INT** — Intersection/junction of the centre lines of two or more differently numbered signed routes in the Interstate, U.S. Highway, or Arkansas State Highway systems. Include T/Y junctions, termini at another numbered route, triple junctions (one point, list all routes), concurrency endpoints where another numbered route crosses, and signed Business/Spur variants (label the suffix). Flag a route crossing itself as `SELF`.
B. **EXIT** — Every exit/interchange from a currently signed/designated Arkansas Interstate as of 2026-12-30: I-30, I-40, I-42 (Springdale/US-412 segment), I-49, I-55, I-57, I-430, I-440, I-530, I-540, I-555, I-630. Include exits to local/county/frontage roads and exits to another Interstate even if no numbered highway crosses there. One point per exit-number/destination interchange per Interstate. Flag rest-area-only ramps `REST_ONLY`.
C. Mark points satisfying both A and B as `BOTH`.

### Exclude
Grade-separated crossings with no connecting ramp/junction; intersections involving only one numbered route and local roads; rail crossings; merely concurrent numbered routes with no crossing numbered route; future/proposed Interstates not currently signed (e.g. Future I-69, unsigned I-49/I-530 extensions); duplicate nodes for divided carriageways.

### Point-location rule (use for every point)
- At-grade intersection: centre line × centre line.
- Interstate exit/interchange: crossing-road centre line × Interstate mainline centre line. If a ramp ends at a crossing/frontage road without crossing the mainline, use the ramp terminal × that road.
- Collapse eastbound/westbound and ramp nodes serving the same exit/destination into one point. Collapse nodes <100 m apart as the same junction. Keep distinct exit numbers/destinations distinct even when close.

### Assignment and de-duplication
Include a point only if its coordinates fall in an assigned county polygon. If it is on a county line, include it and flag `BOUNDARY`; the aggregator will de-duplicate within 150 m across regions. Also include an Arkansas numbered route terminating at the state line at another numbered route, flagged `BORDER_TERMINUS`.

### Method (accuracy over speed)
Preferred: programmatically download the Geofabrik Arkansas extract `https://download.geofabrik.de/north-america/us/arkansas.html` (`arkansas-latest.osm.pbf`), filter ways/relations by `ref` for `I-*`, `US *`, `AR *`, and `highway=motorway_junction` nodes on Interstate routes; compute centre-line intersections and cluster duplicates. Use Osmium/pyosmium/osmfilter if available. Cross-check exit numbers/names against ARDOT or published Interstate exit logs; OSM `ref` tags may lag the I-57 and I-42 designations. If you cannot run code, use Overpass Turbo by county/bounding box and verify every point on the map. Every coordinate must be traceable to a map node or a computed centre-line intersection, never a town centre or approximate ramp location.

### Required output format
Begin with exactly:
```
REGION:
COUNTIES:
TOTAL_UNIQUE:
INT_ONLY:
EXIT_ONLY:
BOTH:
METHOD_SOURCES:
UNCERTAIN_COUNT:
```
Then this CSV header, with rows sorted by COUNTY, then DECIMAL_LAT descending, then DECIMAL_LON ascending:
```
DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTERSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
```
Formats: DMS as `34°53'08.4"N`, `92°22'47.5"W` (0.1 arc-second); decimal degrees to 6 places. TYPE is `INT`, `EXIT`, or `BOTH`. ROUTES lists every numbered route at the point, e.g. `I-40 × AR-365`. INTERSTATE_EXIT is e.g. `I-40 Exit 164` or `—`. CROSSING_OR_CONNECTED_ROAD names the local road for EXIT-only points. NOTES uses flags such as `BOUNDARY`, `SELF`, `BORDER_TERMINUS`, `REST_ONLY`, `CONCURRENCY_END`, or `UNCERTAIN: reason`.

After the CSV, add `UNCERTAIN:` items you included/excluded doubtfully and why, and a `DEDUP_CHECK:` statement explaining how you collapsed dual carriageways and eastbound/westbound ramp nodes. Do not add prose explanations for individual certain points.

Validation examples (Pulaski County): your method should locate 34°53'08.4"N 92°22'47.5"W (AR-365 × I-40/exit), 34°53'00.3"N 92°23'30.8"W (AR-100 × AR-365), and 34°50'28.3"N 92°20'57.1"W (Interstate exit with no numbered route). For the Pulaski assignment, report the approximate offset if your computed point differs from any example.

One physical interchange = one row, even if several Interstates/exit numbers coincide — list all exit numbers in INTERSTATE_EXIT.
TOTAL_UNIQUE must equal INT_ONLY + EXIT_ONLY + BOTH and equal the CSV row count. Verify before returning.
No draft/incomplete returns. If a centre-line point can’t be computed, include it via the ramp-terminal rule flagged UNCERTAIN — don’t withhold rows.
Plain unquoted DMS fields; use × in ROUTES, not ;.
Flag CLOSE_PAIR if within 250 m of another listed point; BOUNDARY if within 150 m of a county line (dedupe against Batch 1 happens at aggregation).
Same exit number at two different locations: keep both, flag DUPLICATE_REF_UNVERIFIED.
Faulkner assignment must check the AR-113 × AR-300 point near Roland (34.939704, −92.641989) that fell just outside the Pulaski polygon.


## YOU HAVE BEEN ASIGNED:

###Prompt 14 — South Timberlands Counties: Bradley, Calhoun, Columbia, Ouachita, Union. No signed Interstate expected — verify; exclude Future I-69. Focus US-63/82/167/278/371 and AR-2/3/15/19/29/33/52/53/79/139/143/160/172/277/354 around El Dorado, Camden, Magnolia, Warren, Junction City and Hampton.
````
