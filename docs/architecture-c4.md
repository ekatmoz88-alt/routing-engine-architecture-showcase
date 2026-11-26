# C4 Architecture – Valhalla Routing Engine

## 1. Context Diagram (Level 0)

```mermaid
flowchart LR
    %% external actors
    actor "City/Map Data Source" as DS
    actor "Client Application" as CA
    actor "Routing Service Operator" as OP

    %% system under design
    system "Valhalla Routing Engine" as VE

    %% relationships
    DS --> VE : provides raw graph & metadata
    CA --> VE : sends HTTP requests (route, locate, isochrone)
    VE --> CA : returns JSON responses
    OP --> VE : configures tile builds, monitors health
    VE --> OP : emits metrics & logs
```

*Description:* The Valhalla routing engine sits between a data source (raw OSM/graph data), client applications (mobile/web), and an operations team. Data flows in both directions: static graph data is imported, while real‑time queries are served over HTTP.

---

## 2. Container / Component Diagram (Level 1 & 2) – Two Concurrent Pipelines

```mermaid
flowchart TB
    %% overall system boundary
    subgraph "Valhalla System"
        direction TB

        %% ---------- Offline Tile‑Graph Build Pipeline ----------
        subgraph "Offline Pipeline – Mjolnir"
            direction TB
            module "Data Ingest" as DI
            module "Tile Builder" as TB
            module "Tile Compressor" as TC
            module "Tile Cache" as TCACHE
        end

        %% ---------- Online Request Pipeline ----------
        subgraph "Online Pipeline"
            direction TB
            module "Tyr HTTP Server" as THS
            module "Baldr Graph Access" as BG
            module "Loki Location Index" as LI
            module "Thor Route Calculator" as RC
            module "Odin Maneuver Generator" as MG
        end
    end

    %% connections within offline pipeline
    DI --> TB : raw OSM / PBF
    TB --> TC : tile data
    TC --> TCACHE : compressed tiles
    TCACHE -->|serve| BG : read‑only access

    %% connections within online pipeline
    THS --> BG : read graph data
    THS --> LI : resolve place names
    THS --> RC : request route
    RC --> BG : traverse edges
    RC --> LI : add via points
    RC --> MG : generate maneuvers
    MG --> THS : return JSON

    %% external interfaces
    actor "Data Import Tool" as DIT
    actor "Client App" as CA

    DIT --> DI : import scripts
    CA --> THS : HTTP requests
    THS --> CA : JSON responses
```

*Description:* The diagram separates two long‑running pipelines:

1. **Offline tile‑graph pipeline (Mjolnir)** – ingests raw graph data, builds hierarchical tiles (Levels 0‑2), compresses them, and stores them in a cache that the online components read from.
2. **Online request pipeline (Tyr + Baldr + Loki + Thor + Odin)** – receives HTTP requests, looks up location data, traverses the tiled graph, computes routes, and returns maneuver instructions.

All node labels are enclosed in double quotes to avoid the “Syntax error in text” rendering problem on GitHub.

---

## 3. Key Inter‑module Interfaces (textual summary)

| From → To | Protocol / Format | Purpose |
|-----------|-------------------|---------|
| Data Ingest → Tile Builder | Custom binary / Protobuf | Parse OSM/PBF, extract nodes/edges. |
| Tile Builder → Tile Compressor | Binary tile format | Compress adjacency lists, enable mmap. |
| Tile Cache → Baldr Graph Access | mmap‑based read API | Provide node/edge lookup by tile_id + offset. |
| Tyr HTTP Server → Loki Location Index | HTTP JSON + Protobuf | Resolve text queries to (lat,lon) candidates. |
| Tyr → Thor Route Calculator | Protobuf `RouteRequest` / `RouteResponse` | Compute turn‑by‑turn route. |
| Thor → Odin Maneuver Generator | Protobuf `ManeuverRequest` / `ManeuverResponse` | Produce turn instructions. |
| Odin → Tyr HTTP Server | JSON HTTP response | Return to client. |

---

*All diagrams are expressed in Mermaid syntax and can be rendered by any Markdown viewer that supports Mermaid (GitHub, VS Code, GitLab, etc.).*