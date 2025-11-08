Got you sir — let’s keep it simple and clean.

Here’s a ready-to-use **`README.md`** for your repo. You can copy–paste this directly.

````markdown
# Drone → Satellite Geolocalizer Backend

This project is a backend service that estimates the GPS location of a **drone / airborne RGB image** by matching it against **near–real-time satellite tiles** over **Thailand and Cambodia**.

Core idea:

1. Maintain an index of satellite tiles (with embeddings) over TH + KH.
2. When a user uploads a drone image, compute its embedding.
3. Use vector search to find the most similar satellite tiles.
4. Return the best tile’s coordinates + confidence and metadata.

---

## Features

- **`POST /v1/locate`**
  - Upload a drone/airborne image (JPEG/PNG).
  - Get back:
    - Latitude / longitude
    - Confidence (0–1)
    - Estimated error radius (meters)
    - Satellite metadata (provider, capture time, resolution, region, tile ID)
    - Optional reverse-geocoded location (country/region/place/address)
    - Top-K candidate satellite tiles (for debugging/inspection)

- **Satellite ingestion & indexing**
  - Fetches recent satellite imagery (e.g. Sentinel-2 via Sentinel Hub).
  - Tiles the imagery into fixed-size patches covering Thailand & Cambodia.
  - Computes embeddings for each tile.
  - Stores embeddings + metadata in a **Qdrant** vector database.

- **Pluggable embedding backend**
  - Starts with a `DummyEmbeddingBackend` (random vectors, just to wire everything).
  - Designed to swap in real cross-view models later (TransGeo, LPN, UAV models, etc.).

---

## Tech Stack

**Backend**

- Python 3.11+
- FastAPI (HTTP API)
- Pydantic (schemas / settings)
- SQLAlchemy 2.x (ORM)
- PostgreSQL (relational DB)
- Qdrant (vector DB)
- PyTorch (for the embedding model)
- sentinelhub-py (for Sentinel Hub integration)
- OpenCV / Pillow / NumPy (image processing)

**Tooling**

- Uvicorn (ASGI server)
- pytest (testing)
- loguru + std logging (logs)

---

## Repository Structure

```text
geo_localizer/
  app/
    main.py             # FastAPI app factory
    core/               # settings, logging
    api/                # routers + endpoints
    schemas/            # Pydantic request/response models
    models/             # SQLAlchemy ORM models
    db/                 # DB session & init
    clients/            # external services (Qdrant, Sentinel Hub, storage, geocoding)
    services/           # business logic (geolocate, embedding, satellite indexing)
    utils/              # helpers (IDs, time, geo, etc.)

  scripts/
    index_satellite_tiles.py  # CLI script to ingest & index tiles

  tests/
    ...                       # unit/integration tests

  README.md
  SPEC.md            # detailed design / spec (see this for full behavior)
  AGENTS.md          # instructions for AI coding agents (Cursor, etc.)
  .env.example
  pyproject.toml or requirements.txt
````

---

## Setup

### 1. Prerequisites

* Python **3.11+**
* PostgreSQL instance (local Docker or remote)
* Qdrant instance (Docker or cloud)
* Sentinel Hub account with:

  * Client ID
  * Client Secret
  * (Optionally) Instance ID

### 2. Environment Variables

Create `.env` at the project root (or copy from `.env.example`) and fill in:

```env
# App
APP_NAME="Geo Localizer"
DEBUG=true

# Database
DATABASE_URL=postgresql+psycopg2://user:password@localhost:5432/geo_localizer

# Qdrant
QDRANT_HOST=localhost
QDRANT_PORT=6333
QDRANT_API_KEY=
QDRANT_USE_HTTPS=false
QDRANT_COLLECTION_SAT_TILES=sat_tiles

# Sentinel Hub
SENTINELHUB_CLIENT_ID=your_client_id
SENTINELHUB_CLIENT_SECRET=your_client_secret
SENTINELHUB_INSTANCE_ID=your_instance_id

# Storage (optional, for image uploads)
STORAGE_ENDPOINT=
STORAGE_BUCKET=
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=

# Geocoding (optional, e.g. Google Maps)
GEOCODING_API_KEY=

# Embedding model
EMBEDDING_MODEL_NAME=dummy
EMBEDDING_VECTOR_DIM=512
```

> In development you can leave some values empty (e.g. geocoding) and use dummy clients.

---

## Installation

From the repo root:

### Using `pip` + `requirements.txt`

```bash
python -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\activate on Windows

pip install -r requirements.txt
```

### Using `pyproject.toml` (optional)

If you use `uv` / `pip` with `pyproject.toml`:

```bash
python -m venv .venv
source .venv/bin/activate

pip install -e .
```

---

## Database Setup

Initialize the PostgreSQL schema:

```bash
python -m app.db.init_db
```

This will create tables for:

* users
* uploads
* predictions
* sat_scenes

---

## Running the API

Start the FastAPI app with Uvicorn:

```bash
uvicorn app.main:create_app --factory --reload
```

By default this will serve on:
`http://localhost:8000`

Useful endpoints:

* Health check: `GET /v1/health/`
* Locate: `POST /v1/locate/`
* Admin ingest: `POST /v1/admin/ingest/`

You can explore the interactive docs at:
`http://localhost:8000/docs`

---

## Example: Locating an Image (cURL)

```bash
curl -X POST "http://localhost:8000/v1/locate/" \
  -F "file=@/path/to/drone_image.jpg" \
  -F "region_hint=KH" \
  -F "max_candidates=10"
```

Example (simplified) response:

```json
{
  "request_id": "7d0ff8ff-...-9c87",
  "status": "success",
  "prediction": {
    "latitude": 11.5623,
    "longitude": 104.8885,
    "confidence": 0.82,
    "estimated_error_m": 300.0,
    "satellite": {
      "provider": "sentinel2",
      "captured_at": "2025-10-01T03:00:00Z",
      "resolution_m": 10.0,
      "tile_id": "KH_2025-10-01_000123",
      "region": "KH"
    },
    "reverse_geocode": null,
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

Right now the embedding backend is a **dummy**, so results are meaningless until you plug in a real model (see below).

---

## Satellite Ingestion

To populate Qdrant with satellite tiles:

```bash
python scripts/index_satellite_tiles.py
```

This will:

1. Build a coarse AOI grid over TH + KH.
2. Request recent Sentinel-2 true-color tiles via Sentinel Hub.
3. Compute embeddings for each tile.
4. Upsert them into Qdrant as points in the `sat_tiles` collection.

See:

* `app/services/satellite_indexer_service.py`
* `app/clients/sentinelhub_client.py`
* `app/clients/qdrant_client.py`

for the ingestion behavior.

---

## Embedding Models

### Current state

* The default implementation is `DummyEmbeddingBackend` in `app/services/embedding_service.py`.
* It returns random vectors (good only to validate the pipeline: API → service → Qdrant).

### How to plug in a real model

1. Implement a new class that satisfies:

   ```python
   class EmbeddingBackend(Protocol):
       name: str
       vector_dim: int

       def embed_drone_image(self, image: Image.Image) -> np.ndarray: ...
       def embed_sat_tile(self, image: Image.Image) -> np.ndarray: ...
   ```

2. Load your cross-view model (e.g. TransGeo / UAV model) inside that class:

   * Initialize PyTorch model on app startup.
   * Handle device placement (CPU/GPU).

3. Update `get_embedding_backend()` to return your implementation based on:

   * `Settings.embedding_model_name` (e.g. `"transgeo"`),
   * And ensure `Settings.embedding_vector_dim` matches.

---

## Development Workflow

1. **Set up environment** (`.env`, DB, Qdrant).
2. **Run API** and confirm `GET /v1/health/`.
3. **Run ingestion** to seed Qdrant with some tiles.
4. Call `POST /v1/locate/` with a test image and inspect the response.
5. Implement and plug in a real embedding backend.
6. Add tests under `tests/` and run:

   ```bash
   pytest
   ```

---

## Where to look for details

* **API contracts:** `app/schemas/locate.py` and `app/api/v1/endpoints/locate.py`
* **Geolocalization flow:** `app/services/geolocate_service.py`
* **Satellite ingestion:** `app/services/satellite_indexer_service.py`
* **Vector DB integration:** `app/clients/qdrant_client.py`
* **Sentinel Hub integration:** `app/clients/sentinelhub_client.py`
* **Configuration:** `app/core/config.py`

For AI agents / Cursor:

* See `AGENTS.md` for coding guidelines and role suggestions.
* See `SPEC.md` for the full architecture and behavior specification.

---