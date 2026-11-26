# Graph Data Model – Valhalla

## 1. Tile Hierarchy (Levels 0‑2)

| Level | Description | Typical Size | Content |
|------|-------------|--------------|---------|
| **Level 0** | World‑level tile – a single large tile covering the entire globe. Used as the root of the hierarchy. | 1 tile | Contains a high‑level summary of the graph (node count, bounding box, summary edge counts). |
| **Level 1** | Regional tiles – partition the world into a grid (e.g., 2ⁿ × 2ⁿ tiles). Each tile covers a fraction of the globe (e.g., 1° × 1°). | ~ 10 k tiles (depends on resolution) | Holds a compact adjacency list for nodes and edges within the region, including forward/backward references. |
| **Level 2** | Local‑detail tiles – further subdivide Level 1 tiles to provide fine‑grained routing detail (e.g., 0.1° × 0.1°). | ~ 1 M tiles | Contains the actual routing geometry (positional coordinates, turn restrictions, speed‑profile data). |

*Each tile is identified by a unique `tile_id` (encoded as an integer). The hierarchy allows the online engine to start at Level 0, quickly narrow down to the relevant Level 1 tile, and then fetch the Level 2 tile for precise routing.*

--- 

## 2. Node Information (`NodeInfo`)

| Field | Type | Description |
|-------|------|-------------|
| `node_id` | `int64` | Unique identifier for the graph node (global across all tiles). |
| `lat` | `double` | Latitude in degrees (WGS‑84). |
| `lon` | `double` | Longitude in degrees (WGS‑84). |
| `flags` | `uint32` | Bit‑field encoding: access restrictions, road class, speed‑category, etc. |
| `metadata` | `map<string,string>` | Key‑value pairs for extra info (e.g., `name`, `ref`, `layer`). |

*Nodes are immutable; updates are performed by rebuilding affected tiles.*

--- 

## 3. Directed Edge (`DirectedEdge`)

| Field | Type | Description |
|-------|------|-------------|
| `edge_id` | `int64` | Global unique identifier for the directed edge. |
| `source_node_id` | `int64` | The node from which the edge originates. |
| `target_node_id` | `int64` | The node at which the edge terminates. |
| `length` | `double` | Travel distance in meters (along the geodesic). |
| `travel_time` | `double` | Expected travel time in seconds (based on speed profile, traffic). |
| `turn_costs` | `map<int,int>` | Costs for each possible exit/turn angle from the source node. |
| `restrictions` | `uint32` | Bit‑field indicating prohibitions (e.g., no‑truck, no‑bike, one‑way). |
| `metadata` | `map<string,string>` | Additional attributes (e.g., `road_class`, `name`). |

*Edges are stored per‑tile; cross‑tile edges contain references to the target tile’s `tile_id`.*

--- 

## 4. Administrative Zones (optional)

| Field | Type | Description |
|-------|------|-------------|
| `zone_id` | `int32` | Identifier for an administrative region (city, county, country). |
| `polygon` | `wkt` | Well‑Known Text geometry defining the zone boundary. |
| `attributes` | `map<string,string>` | Names, ISO codes, etc. |

*Zones are used for restriction filtering and for organizing reporting/metrics.*

--- 

## 5. ER‑Diagram (Mermaid) – Core Relationships

```mermaid
erDiagram
    TILE ||--|{ NODE : contains
    NODE ||--|{ EDGE : source
    NODE ||--|{ EDGE : target
    TILE }o--o{ TILE : "parent/child (hierarchy)"
    ZONE ||--|{ NODE : "restricts"
    EDGE }o--o{ EDGE : "alternate/reverse"
```

*Explanation:*

* **TILE** – a tile entity; contains many **NODE**s.
* **NODE** – identified globally; can be the source or target of many **EDGE**s.
* **EDGE** – directed relationship between two **NODE**s; includes length, travel time, restrictions.
* **TILE → TILE** – parent/child hierarchy (Level 0 → Level 1 → Level 2) enabling progressive refinement.
* **ZONE → NODE** – administrative zones may restrict certain nodes/edges.

--- 

*Diagram rendered with Mermaid syntax; the `erDiagram` keyword is supported in Mermaid‑compatible renderers.*

--- 

*This model is the backbone of Valhalla’s high‑performance routing; all modules (Mjolnir, Baldr, Thor, &c.) operate on this shared data structure.*