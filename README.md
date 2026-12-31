# Copy-and-paste-area

```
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
    DMS_LAT,DMS_LON,DEC_LAT,DEC_LON,COUNTY,NEAREST_PLACE,TYPE,ROUTES,INTE    RSTATE_EXIT,CROSSING_OR_CONNECTED_ROAD,NOTES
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
```
