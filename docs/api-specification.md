# API Specification – Valhalla Routing Engine

## 1. Overview
Valhalla exposes a **REST/JSON** HTTP API as well as a **Google Protobuf** API for internal and high‑throughput clients. The service is hosted by the **Tyr** module and validates requests, consults the tiled graph (Baldr), performs location lookup (Loki), computes routes (Thor), and returns maneuver instructions (Odin).

All endpoints accept and return **JSON** unless otherwise noted; Protobuf definitions are provided for developers who prefer binary serialization.

--- 

## 2. HTTP‑JSON Endpoints

| Method | Path | Description | Request Body | Response Body |
|--------|------|-------------|--------------|---------------|
| **POST** | `/route` | Compute a route between origins and destinations. | `RouteRequest` (see proto) | `RouteResponse` (polyline, legs, maneuvers) |
| **POST** | `/locate` | Search for places, addresses, or points of interest. | `LocateRequest` (query, bounds) | `LocateResponse` (candidate list with lat/lon) |
| **POST** | `/sources_to_targets` | Given a set of source locations and a set of target locations, compute the nearest graph nodes and optionally a route between each pair. | `SourcesToTargetsRequest` | `SourcesToTargetsResponse` (node IDs, optional routes) |
| **POST** | `/isochrone` | Generate isochrone polygons (areas reachable within a given time). | `IsochroneRequest` (center, travel_time, contour_count) | `IsochroneResponse` (polygon coordinates) |

### 2.1 `RouteRequest` (JSON)

```json
{
  "profile": "auto",                 // Driving, truck, transit, bicycle, foot
  "origins": [
    { "lat": 40.706068, "lon": -74.009153 }
  ],
  "destinations": [
    { "lat": 40.7580, "lon": -73.9855 }
  ],
  "flags": {
    "return_polyline": true,
    "return_instructions": true
  }
}
```

### 2.2 `RouteResponse` (JSON)

```json
{
  "code": "Ok",
  "routes": [
    {
      "legs": [
        {
          "steps": [
            {
              "maneuver": "turn-left",
              "destination_name": "Main St",
              "exit": "",
              "distance": 120.5,
              "duration": 45.2,
              "polyline": { "encoded": "..." }
            }
          ],
          "distance": 5000.0,
          "duration": 300.0
        }
      ],
      "summary": "Take Main St to 5th Ave"
    }
  ],
  "waypoints": []
}
```

### 2.3 `LocateRequest` (JSON)

```json
{
  "text": "1600 Amphitheatre Parkway, Mountain View, CA",
  "limit": 5,
  "bounding_box": { "min_lat": 37.3, "max_lat": 37.5, "min_lon": -122.1, "max_lon": -121.9 }
}
```

### 2.4 `LocateResponse` (JSON)

```json
{
  "code": "Ok",
  "results": [
    {
      "name": "Apple Headquarters",
      "lat": 37.4220,
      "lon": -122.0841,
      "distance": 12.3,
      "context": "Mountain View, CA"
    }
  ]
}
```

### 2.5 `SourcesToTargetsRequest` (JSON)

```json
{
  "sources": [
    { "lat": 40.75, "lon": -73.98 }
  ],
  "targets": [
    { "lat": 40.80, "lon": -74.0 }
  ],
  "find_nearest": true
}
```

### 2.6 `IsochroneRequest` (JSON)

```json
{
  "center": { "lat": 40.73, "lon": -73.95 },
  "travel_time": 15,               // minutes
  "contour_count": 3,
  "transport_mode": "auto"
}
```

### 2.7 `IsochroneResponse` (JSON)

```json
{
  "code": "Ok",
  "polygons": [
    { "contour_index": 0, "coordinates": [ [lon, lat], ... ] }
  ]
}
```

--- 

## 3. Protobuf Definitions (simplified)

`syntax = "proto3";`

package `valhalla.services`;

message `RouteRequest` {
  string profile = 1;               // "auto", "truck", "transit", "bicycle", "foot"
  repeated `Waypoint` origins = 2;
  repeated `Waypoint` destinations = 3;
  RouteFlags flags = 4;
}

message `Waypoint` {
  double lat = 1;
  double lon = 2;
}

message `RouteFlags` {
  bool return_polyline = 1;
  bool return_instructions = 2;
}

message `RouteResponse` {
  string code = 1;
  repeated `Route` routes = 2;
}

message `Route` {
  repeated `Leg` legs = 1;
}

message `Leg` {
  repeated `Step` steps = 1;
  double distance = 2;
  double duration = 3;
  string summary = 3;
}

message `Step` {
  string maneuver = 1;
  string destination_name = 2;
  string exit = 3;
  double distance = 4;
  double duration = 5;
  EncodedPolyline polyline = 6;
}

message `EncodedPolyline` {
  string encoded = 1;
}

// --- Locate ---

message `LocateRequest` {
  string text = 1;
  int32 limit = 2;
  BoundingBox bbox = 2;
}

message `BoundingBox` {
  double min_lat = 1;
  double max_lat = 2;
  double min_lon = 3;
  double max_lon = 4;
}

message `LocateResponse` {
  string code = 1;
  repeated `Result` results = 2;
}

message `Result` {
  string name = 1;
  double lat = 2;
  double lon = 3;
  double distance = 3;
  string context = 4;
}

// --- SourcesToTargets ---

message `SourcesToTargetsRequest` {
  repeated `Waypoint` sources = 1;
  repeated `Waypoint` targets = 2;
  bool find_nearest = 2;
}

message `SourcesToTargetsResponse` {
  string code = 1;
  repeated `NodePair` node_pairs = 2;
}

message `NodePair` {
  int64 source_node_id = 1;
  int64 target_node_id = 2;
  repeated `Route` routes = 2;
}

// --- Isochrone ---

message `IsochroneRequest` {
  int64 center_lat = 1;   // scaled by 1e5
  int64 center_lon = 2;
  int32 travel_time_minutes = 3;
  int32 contour_count = 4;
  string transport_mode = 5;   // "auto", "transit", "bicycle", "foot"
}

message `IsochroneResponse` {
  string code = 1;
  repeated `Polygon` polygons = 2;
}

message `Polygon` {
  repeated `LatLng` outer = 1;
}

message `LatLng` {
  int64 lat = 1;   // scaled by 1e5
  int64 lon = 2;
}

--- 

## 4. OpenAPI 3.1 Excerpt (Key Methods)

```yaml
openapi: 3.1.0
info:
  title: Valhalla Routing Engine API
  version: v1.0
servers:
  - url: https://valhalla.example.com/v1
paths:
  /route:
    post:
      summary: Compute a route
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RouteRequest'
      responses:
        '200':
          description: Successful route computation
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RouteResponse'
  /locate:
    post:
      summary: Search for places
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LocateRequest'
      responses:
        '200':
          description: Search results
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LocateResponse'
  /sources_to_targets:
    post:
      summary: Resolve sources to target nodes
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SourcesToTargetsRequest'
      responses:
        '200':
          description: Node‑pair results
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SourcesToTargetsResponse'
  /isochrone:
    post:
      summary: Generate isochrone polygons
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/IsochroneRequest'
      responses:
        '200':
          description: Polygon collections
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/IsochroneResponse'

components:
  schemas:
    RouteRequest:
      type: object
      properties:
        profile:
          type: string
          enum: [auto, truck, transit, bicycle, foot]
        origins:
          type: array
          items:
            $ref: '#/components/schemas/Waypoint'
        destinations:
          type: array
          items:
            $ref: '#/components/schemas/Waypoint'
        flags:
          $ref: '#/components/schemas/RouteFlags'
    Waypoint:
      type: object
      properties:
        lat:
          type: number
        lon:
          type: object
          properties:
            lat:
              type: number
            lon:
              type: number
    RouteFlags:
      type: object
      properties:
        return_polyline:
          type: boolean
        return_instructions:
          type: boolean
    RouteResponse:
      type: object
      properties:
        code:
          type: string
        routes:
          type: array
          items:
            $ref: '#/components/schemas/Route'
```

--- 

## 5. Sequence Diagram – HTTP Request Processing (Mermaid)

```mermaid
sequenceDiagram
    participant Client as C
    participant Tyr HTTP Server as THS
    participant Loki Location Index as LI
    participant Baldr Graph Access as BG
    participant Thor Route Calculator as RC
    participant Odin Maneuver Generator as MG
    participant JSON Response as R

    C->>THS: POST /route (JSON RouteRequest)
    THS->>LI: resolve origin/destination names (if text provided)
    LI-->>THS: candidate lat/lon points
    THS->>BG: load tiled graph for given tiles
    THS->>RC: compute route request
    RC->>BG: traverse graph, Dijkstra/A*
    BG-->>RC: edge data, travel times
    RC->>MG: generate maneuver instructions
    MG-->>RC: turn list
    RC->>THS: assemble RouteResponse
    THS->>R: return JSON RouteResponse
    R-->>C: 200 OK + JSON
```

*The diagram shows the flow from the client HTTP request through the Tyr front‑door, location resolution, graph traversal, route computation, and maneuver generation before the final JSON response is sent back.*

--- 

*All OpenAPI and Protobuf snippets are illustrative; the real Valhalla codebase defines additional options, enums, and error codes.*