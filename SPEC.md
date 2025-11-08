Alright sir, here’s a complete **`SPEC.md`** you can drop into the repo. It’s written to be agent-friendly (Cursor, GPT-5, Claude, etc.) and senior-dev friendly.

````markdown
# SPEC.md – Drone → Satellite Geolocalizer Backend

## 1. Purpose

This document specifies the backend system that:

- Accepts a **drone / airborne RGB image** (single frame).
- Estimates its **GPS location (latitude, longitude)** by matching it against **satellite tiles** over **Thailand and Cambodia**.
- Uses:
  - A **cross-view embedding model** (drone ↔ satellite).
  - A **vector database** (Qdrant) storing embeddings of satellite tiles.
  - Near–real-time satellite imagery (latest available up to N days old) from **Sentinel Hub** (Sentinel-2 initially).

### Goals

- Provide a clean, modular backend architecture suitable for:
  - Senior engineers
  - AI coding agents (Cursor, GPT-5, Claude, etc.)
- Make embedding backends **pluggable**:
  - Start with a dummy/random backend for plumbing tests.
  - Later swap in real models (TransGeo, LPN / University-1652, UAV-VisLoc, etc.).
- Maintain clear separation of concerns:
  - API layer (FastAPI) vs.
  - Services (business logic) vs.
  - Clients (external APIs) vs.
  - DB/Models vs.
  - Config/infra.

---

## 2. Scope

### In Scope

- Single backend service (FastAPI) exposing a set of HTTP endpoints:
  - Health check.
  - `POST /v1/locate/` – main image → location endpoint.
  - `POST /v1/admin/ingest/` – manual satellite ingestion trigger (for development / ops).
- Satellite ingestion & indexing into Qdrant:
  - Use Sentinel Hub to fetch recent Sentinel-2 tiles over TH + KH.
  - Compute embeddings for each tile.
  - Store in Qdrant with metadata (tile id, lat/lng center, region, captured_at, etc.).
- SQL database schema for:
  - `users`, `uploads`, `predictions`, `sat_scenes`.
- Configuration via environment variables (`.env`).
- Basic (optional) reverse geocoding integration via a geocoding client.

### Out of Scope

- Frontend UI (beyond docs/example calls).
- On-demand satellite tasking (no “capture now”).
- Sub-meter/cadastral accuracy.
- Complex auth/roles; assume minimal auth or none in early stages.
- Full training pipelines (we only define integration points for models).

---

## 3. Non-Functional Requirements

- **Language**: Python 3.11+
- **Framework**: FastAPI
- **Performance**:
  - Target p95 latency for `/v1/locate/` <= 5 seconds (with GPU + reasonable index size).
  - Initial throughput target: 1–10 QPS, with horizontal scaling possible.
- **Availability**:
  - API should degrade gracefully if Qdrant or Sentinel Hub is temporarily unavailable (proper HTTP error responses).
- **Extensibility**:
  - Must be easy to plug new embedding backends and satellite providers in.
- **Testability**:
  - Major flows should be testable with mock Qdrant / mock Sentinel Hub.
  - Unit tests for services; minimal integration tests for `/v1/locate/`.

---

## 4. Architecture Overview

### 4.1 High-Level Components

- **FastAPI app** (`app/main.py`):
  - App factory pattern (`create_app()`).
  - Registers v1 routers.

- **API Layer** (`app/api/`):
  - `app/api/v1/router.py`: aggregates v1 route modules.
  - `app/api/v1/endpoints/health.py`: health check.
  - `app/api/v1/endpoints/locate.py`: image → location endpoint.
  - `app/api/v1/endpoints/admin.py`: manual ingestion trigger.
  - `app/api/deps.py`: DI dependencies (DB, settings, Qdrant client).

- **Services** (`app/services/`):
  - `geolocate_service.py`: main geolocalization flow.
  - `embedding_service.py`: model backend interface & selection.
  - `satellite_indexer_service.py`: ingestion/indexing from Sentinel Hub.
  - `reverse_geocode_service.py` (optional): reverse geocoding.

- **Clients** (`app/clients/`):
  - `qdrant_client.py`: Qdrant wrapper (collection ensure, search, upsert).
  - `sentinelhub_client.py`: Sentinel Hub requests (true-color tiles).
  - `storage_client.py`: upload drone images or other binary blobs.
  - `geocoding_client.py`: reverse geocoding API abstraction.

- **Data / DB**:
  - `app/models/`: SQLAlchemy ORM models (User, Upload, Prediction, SatScene, Base).
  - `app/db/session.py`: async engine + session factory.
  - `app/db/init_db.py`: create-all script.

- **Core / Utilities**:
  - `app/core/config.py`: Pydantic settings, env parsing.
  - `app/core/logging.py`: logging setup.
  - `app/utils/`: IDs, time, geo helpers.

- **Scripts**:
  - `scripts/index_satellite_tiles.py`: CLI entry to run satellite indexing manually.

---

## 5. Data Models

### 5.1 Core DB Tables (SQLAlchemy)

#### `users`

- `id: str` (PK, UUID string)
- `email: str` (unique, indexed)
- `name: str`
- `created_at: datetime` (timezone-aware)

#### `uploads`

Represents a drone/airborne image upload.

- `id: str` (PK, UUID string)
- `user_id: str | None` (FK -> users.id, nullable, `ondelete=SET NULL`)
- `image_url: str` (URL in storage)
- `region_hint: str` (e.g. `"KH"`, `"TH"`, `"AUTO"`)
- `status: str` (e.g. `"DONE"`, `"FAILED"`, `"PROCESSING"`)
- `created_at: datetime` (timezone-aware)
- Relationship:
  - `prediction: Prediction | None` (1-to-1; an upload may have one prediction)

#### `predictions`

Represents a geolocation result for a given upload.

- `id: str` (PK, UUID string; can match `request_id` returned to client)
- `upload_id: str` (FK -> uploads.id, `ondelete=CASCADE`)
- `latitude: float`
- `longitude: float`
- `confidence: float` (0–1)
- `estimated_error_m: float`
- `tile_id: str` (ID for the best satellite tile in Qdrant)
- `sat_captured_at: datetime` (time the satellite image was taken)
- `model_name: str` (e.g. `"dummy"`, `"transgeo_v1"`)
- `created_at: datetime` (time prediction was created)
- Relationship:
  - `upload: Upload` (back_populates `prediction`)

#### `sat_scenes`

Represents satellite scenes/products used in ingestion.

- `id: str` (PK — product ID or custom ID)
- `provider: str` (e.g. `"sentinel2"`)
- `captured_at: datetime` (satellite acquisition time)
- `region: str` (e.g. `"KH"`, `"TH"`)
- `cloud_coverage: float`
- `indexed: bool` (whether we have ingested/indexed it)
- (fields can be extended later for multi-provider support)

---

## 6. Vector DB Schema (Qdrant)

### 6.1 Collection: `sat_tiles`

Qdrant collection for satellite tiles (satellite imagery patches).

- **Vector dimension**: `Settings.embedding_vector_dim` (e.g. 512)
- **Distance metric**: Cosine (or Dot-product), as configured in `qdrant_client.ensure_sat_tiles_collection`.

**Payload fields** (minimum):

- `tile_id: str`  
  Unique tile identifier (e.g. `"KH_11.5623_104.8885_2025-10-01T03:00:00Z"`).
- `lat_center: float`  
  Latitude of tile center (WGS84).
- `lng_center: float`  
  Longitude of tile center (WGS84).
- `bbox: list[float]`  
  [min_lon, min_lat, max_lon, max_lat] or equivalent, depending on BBox convention.
- `captured_at: str` (ISO datetime)
- `provider: str` (e.g. `"sentinel2"`)
- `region: str` (e.g. `"KH"`, `"TH"`)
- `cloud_coverage: float | None`
- `resolution_m: float` (e.g. 10.0 for Sentinel-2)

Agents must maintain this payload shape for compatibility with `GeolocateService`.

---

## 7. Embedding Backend Contract

### 7.1 Interface

Located in `app/services/embedding_service.py`.

```python
class EmbeddingBackend(Protocol):
    name: str
    vector_dim: int

    def embed_drone_image(self, image: Image.Image) -> np.ndarray:
        ...

    def embed_sat_tile(self, image: Image.Image) -> np.ndarray:
        ...
````

* `name` – unique identifier for the backend (e.g. `"dummy"`, `"transgeo"`, `"lpn_uav"`).
* `vector_dim` – embedding dimension, must equal `Settings.embedding_vector_dim`.
* `embed_drone_image`:

  * Input: PIL RGB image (drone/airborne).
  * Output: numpy array of shape `(vector_dim,)`, dtype `float32`.
* `embed_sat_tile`:

  * Input: PIL RGB image (satellite tile).
  * Output: numpy array of shape `(vector_dim,)`.

### 7.2 Default Implementation

`DummyEmbeddingBackend`:

* Returns random `float32` vectors using a fixed seed (for deterministic tests).
* Used only to validate the pipeline and for early development.
* **Not** for production accuracy.

### 7.3 Future Implementations (Examples)

* `TransGeoBackend`:

  * Wraps a TransGeo model (Transformer-based cross-view embedding).
* `LpnUavBackend`:

  * Wraps LPN / University-1652 / UAV-VisLoc trained models for drone↔satellite.

The backend selection happens in `get_embedding_backend()` (in `embedding_service.py`) based on `Settings.embedding_model_name`.

---

## 8. API Spec

### 8.1 `GET /v1/health/`

**Purpose**: Health check endpoint.

**Response 200**

```json
{
  "status": "ok"
}
```

Response schema: `HealthResponse` (`app/schemas/common.py`).

---

### 8.2 `POST /v1/locate/`

**Purpose**: Accept a drone/airborne RGB image and return an estimated location.

**Content-Type**: `multipart/form-data`.

**Request fields:**

* `file`: image file

  * Required
  * MIME types: `image/jpeg`, `image/png`

**Query parameters** (parsed into `LocateQueryParams`):

* `region_hint` (string, optional)

  * `"KH" | "TH" | "AUTO"`
  * Default: `"AUTO"`
  * Used to restrict search to a region, or use all supported regions when `"AUTO"`.
* `max_candidates` (int, optional)

  * Default: `10`
  * Range: `[1, 50]`
* `max_capture_age_days` (int, optional)

  * Default: `30`
  * Meaning: maximum age (in days) of satellite imagery used.
* `min_capture_date` (ISO date, optional)

  * If provided, overrides the age-based filter.
  * Example: `2025-10-01`.

**Response (200 OK)**

Response schema: `LocatePredictionResponse` (`app/schemas/locate.py`).

```json
{
  "request_id": "uuid",
  "status": "success",
  "prediction": {
    "latitude": 11.5623,
    "longitude": 104.8885,
    "confidence": 0.84,
    "estimated_error_m": 250.0,
    "satellite": {
      "provider": "sentinel2",
      "captured_at": "2025-10-01T03:00:00Z",
      "resolution_m": 10.0,
      "tile_id": "KH_2025-10-01_000123",
      "region": "KH"
    },
    "reverse_geocode": {
      "provider": "google",
      "country": "Cambodia",
      "region": "Phnom Penh",
      "place": "Chroy Changvar",
      "formatted_address": "Some address..."
    },
    "candidates": [
      {
        "tile_id": "KH_2025-10-01_000123",
        "latitude": 11.5623,
        "longitude": 104.8885,
        "score": 0.93
      }
    ]
  }
}
```

**Error responses**

* `400 Bad Request`

  * Unsupported image type.
  * Missing file.
* `422 Unprocessable Entity`

  * Invalid query params (out of bounds).
* `500 Internal Server Error`

  * Any internal error in geolocalization.

---

### 8.3 `POST /v1/admin/ingest/`

**Purpose**: Trigger satellite ingestion/indexing for development / manual operations.

**Request**: No body.

**Response (200 OK)**

Response schema: `SatelliteIndexStatsResponse` (`app/schemas/satellite.py`):

```json
{
  "region": "KH,TH",
  "tiles_indexed": 1234,
  "scenes_processed": 42,
  "started_at": "2025-10-01T03:00:00Z",
  "finished_at": "2025-10-01T03:10:00Z"
}
```

> Note: In production, this endpoint should be protected by admin auth (not specified here, left to infra).

---

## 9. Geolocalization Flow (Detailed)

Defined in `GeolocateService` (`app/services/geolocate_service.py`).

### 9.1 Steps

1. **Request ID + Timestamp**

   * Generate `request_id` (UUID).
   * Capture current UTC time `now`.

2. **Image Decode**

   * Read `image_bytes` from `UploadFile`.
   * Decode with Pillow:

     * `Image.open(io.BytesIO(image_bytes)).convert("RGB")`.

3. **Embedding**

   * Get backend: `backend = get_embedding_backend()`.
   * `embedding = backend.embed_drone_image(image)` → `np.ndarray (vector_dim,)`.
   * Convert `embedding` to list for Qdrant: `embedding_list = embedding.tolist()`.

4. **Region / Time Filters**

   * Determine `regions`:

     * If `query_params.region_hint` in (`"KH"`, `"TH"`):

       * `regions = [region_hint]`
     * Else:

       * `regions = Settings.sat_region_codes` (e.g. `["KH", "TH"]`).
   * Determine `min_capture_iso`:

     * If `min_capture_date` provided:

       * `min_capture_iso = query_params.min_capture_date.isoformat()`.
     * Else:

       * `min_capture_iso = (today - max_capture_age_days).isoformat()`.

5. **Vector Search (Qdrant)**

   * Call `search_sat_tiles()` with:

     * `query_vector = embedding_list`
     * `top_k = query_params.max_candidates`
     * `regions = regions`
     * `min_capture_iso = min_capture_iso`
     * `max_cloud_coverage = Settings.sat_max_cloud_coverage`
   * Receive list of hits (each with `id`, `score`, and `payload`).

6. **Candidates Construction**

   * For each hit:

     * Extract payload:

       * `tile_id` (payload `tile_id` or fallback to `hit.id`).
       * `lat_center`, `lng_center`.
       * `score`.
     * Build `CandidateTile` Pydantic object.
   * If no candidates:

     * Raise a domain error → mapped to HTTP 500 (or 404 if desired).

7. **Best Candidate Selection (MVP)**

   * Select `best = candidates[0]`.
   * Extract metadata from corresponding hit payload.
   * Construct `SatelliteMetadata` with:

     * `provider`, `captured_at`, `resolution_m`, `tile_id`, `region`.

8. **Confidence & Error Radius (MVP)**

   * `confidence = float(best.score)`.
   * `estimated_error_m = 300.0` (constant at first).
   * Later improvements:

     * Map from embedding margin (score difference between top-1 and top-2).
     * Use tile size and any calibration experiments.

9. **Reverse Geocoding (Optional)**

   * Call `geocoding_client.reverse_geocode(lat, lng)` if geocoding is configured.
   * Attach the result to `reverse_geocode` field (or `null`).

10. **Persist Prediction (Future Implementation)**

    * Create an `Upload` row (with optional storage URL).
    * Create a `Prediction` row.
    * This persistence is optional in early PoC; later phases should implement it.

11. **Build Response**

    * `PredictionPayload` with:

      * `latitude`, `longitude`, `confidence`,
      * `estimated_error_m`, `satellite`, `reverse_geocode`, `candidates`.
    * `LocatePredictionResponse` with:

      * `request_id`, `"success"`, `prediction`.

---

## 10. Satellite Ingestion Flow (Detailed)

Defined in `SatelliteIndexerService` (`app/services/satellite_indexer_service.py`) and CLI script `scripts/index_satellite_tiles.py`.

### 10.1 Steps

1. **Load Settings**

   * `settings = get_settings()`.
   * Regions: `settings.sat_region_codes` (default: `["KH", "TH"]`).
   * Max age: `settings.sat_max_capture_age_days`.

2. **AOI Grid**

   * `aoi_cells = build_aoi_grid(settings.sat_region_codes)`.
   * Each `AoiCell` has:

     * `bbox: BBox` (WGS84 coordinates).
     * `region: str`.

3. **Time Window**

   * `end_date = today`.
   * `start_date = end_date - sat_max_capture_age_days`.

4. **Sentinel Hub Config**

   * `sh_config = build_sh_config()` (user’s credentials).
   * For each cell:

     * Call `request_truecolor_tile(bbox, (start_date, end_date), config=sh_config)`.
     * This returns a `SentinelTile` with:

       * `image: np.ndarray`
       * `bbox: BBox`
       * `captured_at: datetime`
       * `provider: "sentinel2"`
       * `region: "KH" / "TH"`
       * `cloud_coverage: float | None`

5. **Embedding**

   * Convert tile image to PIL (helper on `SentinelTile` or manual).
   * `vec = backend.embed_sat_tile(pil_image)` → `np.ndarray (vector_dim,)`.
   * Convert to list.

6. **Point Struct**

   * For each tile, build `PointStruct` (Qdrant):

     * `id: tile_id` (unique string).
     * `vector`: embedding list.
     * `payload`:

       * `tile_id`
       * `lat_center`, `lng_center` from `bbox.center`.
       * `bbox` as list.
       * `captured_at` ISO string.
       * `provider`, `region`, `cloud_coverage`, `resolution_m`.

7. **Batch Upsert**

   * Call `upsert_sat_tiles(points)` to Qdrant.
   * Ensure Qdrant collection exists (`ensure_sat_tiles_collection` somewhere in startup/admin).

8. **Scene Tracking**

   * (Future) Update `SatScene` rows to mark scenes as `indexed`.
   * Allows incremental indexing and skip duplicates.

9. **Return Stats**

   * `SatelliteIndexStatsResponse` with:

     * `region`: comma-separated regions used.
     * `tiles_indexed`: count of Qdrant points created.
     * `scenes_processed`: count of Sentinel scenes/tiles.
     * `started_at`, `finished_at`.

---

## 11. Configuration

All config is handled via `app/core/config.py` using Pydantic settings.

### 11.1 Key Settings

* App:

  * `app_name`
  * `api_v1_prefix` (default `/v1`)
  * `debug`

* DB:

  * `database_url`
    e.g. `postgresql+psycopg2://user:password@localhost:5432/geo_localizer`

* Qdrant:

  * `qdrant_host`
  * `qdrant_port`
  * `qdrant_use_https`
  * `qdrant_api_key`
  * `qdrant_collection_sat_tiles`

* Sentinel Hub:

  * `sentinelhub_client_id`
  * `sentinelhub_client_secret`
  * `sentinelhub_instance_id`

* Storage:

  * `storage_endpoint`
  * `storage_bucket`
  * `storage_access_key`
  * `storage_secret_key`

* Geocoding:

  * `geocoding_api_key`

* Embedding model:

  * `embedding_model_name` (e.g. `"dummy"`, `"transgeo"`)
  * `embedding_vector_dim` (int, e.g. 512)

* Satellite ingest:

  * `sat_region_codes` (list of region codes, default `["KH", "TH"]`)
  * `sat_max_cloud_coverage` (float, e.g. 20.0)
  * `sat_max_capture_age_days` (int, e.g. 30)

Agents must keep `Settings` in sync with `.env.example` and `README.md`.

---

## 12. Testing

### 12.1 Unit Tests

* `tests/test_health.py`

  * Test `GET /v1/health/` returns 200 and `{"status": "ok"}`.

* `tests/test_locate_endpoint.py`

  * Use test client to:

    * POST a small JPEG/PNG file to `/v1/locate/`.
    * Mock embedding backend to return a fixed vector.
    * Mock Qdrant client to return predetermined hits.
    * Assert response matches expected shape and uses hit payload correctly.

### 12.2 Integration Tests (Optional)

* Spin up:

  * Local Postgres.
  * Local Qdrant.
* Run ingestion with dummy backend:

  * Confirm Qdrant has points in `sat_tiles`.
* Hit `/v1/locate/` and confirm:

  * Non-empty candidates.
  * Reasonable response structure.

---

## 13. Evolution / Roadmap Hooks

This spec is designed so you can grow the system without breaking everything.

### 13.1 Swapping Models

* Add new backend in `embedding_service.py`.
* Update `Settings.embedding_model_name` and `Settings.embedding_vector_dim`.
* Ensure Qdrant is re-indexed with new embedding dimension.

### 13.2 New Satellite Providers

* Add new client module (e.g. `planet_client.py`).
* Add provider-specific ingestion in `satellite_indexer_service.py`.
* Mark payload `provider` field accordingly.

### 13.3 Improved Geolocalization

* Implement feature matching refinement:

  * For top-K candidate tiles:

    * Warp satellite tile if needed.
    * Use ORB/SIFT/other descriptors to compute match score.
  * Re-rank candidates accordingly.
* Calibrate mapping from `hit.score` to `confidence` and `estimated_error_m`.

---

## 14. Invariants & Don’ts

* **Do not** change the structure of `LocatePredictionResponse` without:

  * Updating `app/schemas/locate.py`.
  * Updating this `SPEC.md`.
  * Updating tests.

* **Do not** modify Qdrant payload keys in a way that breaks:

  * `GeolocateService` (expects specific keys).
  * `SatelliteIndexerService` (produces those keys).

* **Do not** put heavy logic in API endpoint handlers:

  * All nontrivial flows must live in `services/`.

* **Do not** hardcode secrets:

  * All secrets must be read from environment via `Settings`.

---

This spec is the reference for behavior & architecture. Any substantial change to API contracts, core flows, or data models should be reflected here and in corresponding tests.

```