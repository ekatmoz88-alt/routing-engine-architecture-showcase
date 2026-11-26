# Routing Engine Architecture Showcase

## Overview
**Valhalla** is a multimodal routing engine designed for high‑performance navigation services. It serves as the core navigation service for many mapping platforms, providing tile‑based graph storage, fast location search, route calculation, and maneuver generation via a set of specialized modules.

## Solved Problems
- **Large‑scale graph storage** – efficiently store and query directed graph data covering entire regions or the world.
- **Tile‑based tiling** – partition the graph into manageable tiles (levels of detail) for fast access and update.
- **Location search** – support fuzzy, autocomplete, and category‑based place discovery (Loki module).
- **Route computation** – calculate optimal routes considering traffic, restrictions, and multimodal constraints (Thor module).
- **Maneuver generation** – turn‑by‑turn instructions with exit numbers, lane guidance, and spoken prompts (Odin module).
- **HTTP/REST API exposure** – expose routing and search capabilities via a clean REST interface (Tyr module) for client applications.

## Module Composition
| Module | Responsibility |
|--------|----------------|
| **Mjolnir** | Tile‑graph builder – reads raw graph data, constructs hierarchical tile layers (Levels 0‑2), performs edge contraction and compression. |
| **Baldr** | Graph access layer – provides APIs for reading node/edge data, walking the graph, and performing geospatial queries. |
| **Loki** | Place/location search – indexes street names, points of interest, and supports reverse geocoding. |
| **Thor** | Route calculation – implements Dijkstra/A* with time‑dependent edge weights, supports vehicle profile, and produces intermediate via points. |
| **Odin** | Maneuver generation – converts route polylines into turn instructions, includes exit numbers, roundabout handling, and linguistic generation. |
| **Tyr** | HTTP/REST API – front‑door for external clients; handles `/route`, `/locate`, `/sources_to_targets`, `/isochrone` endpoints, validates requests, and returns JSON responses. |

## Technology Stack
- **Language:** C++ (primary), with Python bindings for some utilities.
- **Build System:** CMake + GN (for Android/Chrome components).
- **Storage:** Custom binary graph format, indexed by tile IDs; supports mmap‑based access.
- **Spatial Index:** Quadtree‑like tile hierarchy; each tile contains a compact adjacency list.
- **Network Protocol:** Google Protobuf for internal RPC (ZRPC) and for the external API bindings.
- **HTTP Server:** Integrated lightweight HTTP server (often CivetWeb or similar) serving Tyr endpoints.
- **Testing:** Unit tests + integration test suites; CI uses GitHub Actions.

## Directory Layout (relevant parts)
```
routing-engine-architecture-showcase/
├─ README.md
├─ docs/
│   ├─ architecture-c4.md
│   ├─ graph-data-model.md
│   ├─ api-specification.md
│   └─ openapi.yaml
└─ .github/
   └─ workflows/
       └─ ci.yml
```

---
*This showcase does **not** contain the hidden `.git` folder or any company‑specific identifiers. All code snippets and descriptions are derived from the public Valhalla source tree.*