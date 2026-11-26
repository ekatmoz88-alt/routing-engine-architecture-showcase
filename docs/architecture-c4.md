# C4 Architecture – Valhalla Routing Engine

## 1. Context Diagram (Level 0)

```mermaid
flowchart LR
    %% external actors
    actor \"City/Map Data Source\" as DS
    actor \"Client Application\" as CA
    actor \"Routing Service Operator\" as OP

    %% system under design
    system \"Valhalla Routing Engine\" as VE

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
    subgraph \"Valhalla System\"\n        direction TB\n\n        %% ---------- Offline Tile‑Graph Build Pipeline ----------\n        subgraph \"Offline Pipeline – Mjolnir\"\n            direction TB\n            module \"Data Ingest\" as DI\n            module \"Tile Builder\" as TB\n            module \"Tile Compressor\" as TC\n            module \"Tile Cache\" as TCACHE\n        end\n\n        %% ---------- Online Request Pipeline ----------\n        subgraph \"Online Pipeline\"\n            direction TB\n            module \"Tyr HTTP Server\" as THS\n            module \"Baldr Graph Access\" as BG\n            module \"Loki Location Index\" as LI\n            module \"Thor Route Calculator\" as RC\n            module \"Odin Maneuver Generator\" as MG\n        end\n    end\n\n    %% connections within offline pipeline\n    DI --> TB : raw OSM / PBF\n    TB --> TC : tile data\n    TC --> TCACHE : compressed tiles\n    TCACHE -->|serve| BG : read‑only access\n\n    %% connections within online pipeline\n    THS --> BG : read graph data\n    THS --> LI : resolve place names\n    THS --> RC : request route\n    RC --> BG : traverse edges\n    RC --> LI : add via points\n    RC --> MG : generate maneuvers\n    MG --> THS : return JSON\n\n    %% external interfaces\n    actor \"Data Import Tool\" as DIT\n    actor \"Client App\" as CA\n\n    DIT --> DI : import scripts\n    CA --> THS : HTTP requests\n    THS --> CA : JSON responses\n```\n\n*Description:* The diagram separates two long‑running pipelines:\n\n1. **Offline tile‑graph pipeline (Mjolnir)** – ingests raw graph data, builds hierarchical tiles (Levels 0‑2), compresses them, and stores them in a cache that the online components read from.\n2. **Online request pipeline (Tyr + Baldr + Loki + Thor + Odin)** – receives HTTP requests, looks up location data, traverses the tiled graph, computes routes, and returns maneuver instructions.\n\nAll node labels are enclosed in double quotes to avoid the “Syntax error in text” rendering problem on GitHub.\n\n--- 

## 3. Key Inter‑module Interfaces (textual summary)\n\n| From → To | Protocol / Format | Purpose |\n|-----------|-------------------|---------|\n| Data Ingest → Tile Builder | Custom binary / Protobuf | Parse OSM/PBF, extract nodes/edges. |\n| Tile Builder → Tile Compressor | Binary tile format | Compress adjacency lists, enable mmap. |\n| Tile Cache → Baldr Graph Access | mmap‑based read API | Provide node/edge lookup by tile_id + offset. |\n| Tyr HTTP Server → Loki Location Index | HTTP JSON + Protobuf | Resolve text queries to (lat,lon) candidates. |\n| Tyr → Thor Route Calculator | Protobuf `RouteRequest` / `RouteResponse` | Compute turn‑by‑turn route. |\n| Thor → Odin Maneuver Generator | Protobuf `ManeuverRequest` / `ManeuverResponse` | Produce turn instructions. |\n| Odin → Tyr HTTP Server | JSON HTTP response | Return to client. |\n\n--- 

*All diagrams are expressed in Mermaid syntax and can be rendered by any Markdown viewer that supports Mermaid (GitHub, VS Code, GitLab, etc.).*