Here’s a clean, ready-to-paste **`AGENTS.md`**, sir.

````markdown
# AGENTS.md

This file is a guide for **AI coding agents** (Cursor, GPT-5, Claude, etc.) working on this repository.

The project is a **Drone → Satellite Geolocalizer Backend**:
- Accept a drone/airborne RGB image.
- Embed it with a cross-view (drone ↔ satellite) model.
- Search a **Qdrant** vector DB of satellite tiles (from Sentinel Hub).
- Return an estimated GPS location over **Thailand & Cambodia** with confidence + metadata.

Agents should read this before making changes.

---

## 1. Setup Commands

### Environment

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
````

### Install dependencies

If using `requirements.txt`:

```bash
pip install -r requirements.txt
```

If using `pyproject.toml`:

```bash
pip install -e .
```

### Initialize database

```bash
python -m app.db.init_db
```

### Run the API (dev mode)

```bash
uvicorn app.main:create_app --factory --reload
```

API base URL in dev:
`http://localhost:8000`

### Run tests

```bash
pytest
```

> Agents: **do not modify `.env` directly**. If settings need to change, update `app/core/config.py` and `.env.example`, and mention in comments/commit message.

---

## 2. Project Overview (for Agents)

### Purpose

Backend service that performs **cross-view geolocalization**:

* Input: single overhead-ish RGB image from a drone/aircraft.
* Output:

  * Latitude / longitude
  * Confidence score
  * Estimated error radius (meters)
  * Satellite metadata (provider, capture time, resolution, region, tile id)
  * Optional reverse-geocoded address
  * Top-K candidate tiles (for debugging)

### Key Components

* **API layer (`app/api/`)**

  * FastAPI routers & endpoints (v1).
  * Request/response models live in `app/schemas/`.

* **Services (`app/services/`)**

  * `geolocate_service.py`: main geolocation flow:

    * Decode image → embed → Qdrant search → compute result.
  * `embedding_service.py`: abstraction over embedding backends:

    * Currently `DummyEmbeddingBackend` (random vectors).
    * Future: TransGeo / LPN / UAV-specific models.
  * `satellite_indexer_service.py`: fetch satellite tiles from Sentinel Hub and index them in Qdrant.
  * `reverse_geocode_service.py` (optional): call geocoding provider.

* **Clients (`app/clients/`)**

  * `qdrant_client.py`: Qdrant wrapper (search + upsert).
  * `sentinelhub_client.py`: Sentinel Hub wrapper (true-color tiles).
  * `storage_client.py`: abstraction for S3/GCS/local storage.
  * `geocoding_client.py`: abstraction for reverse geocoding.

* **Data / DB (`app/models/`, `app/db/`)**

  * SQLAlchemy models:

    * `User`, `Upload`, `Prediction`, `SatScene`.
  * Async Postgres session via `asyncpg`.

* **Core (`app/core/`)**

  * `config.py`: all settings (read from env).
  * `logging.py`: logging configuration.

* **Utilities (`app/utils/`)**

  * `ids.py`: request IDs, etc.
  * `time.py`: UTC helpers.
  * `geo.py`: AOI grid, bbox helpers.
  * `images.py`: any shared image utils (if added).

Agents MUST keep module boundaries:

* Route handlers: thin, orchestration only.
* Business logic: in `services/`.
* External APIs / SDKs: in `clients/`.

---

## 3. Files Agents Should Read First

Before making major changes, agents should read:

1. `README.md` – high-level overview & setup.
2. `SPEC.md` – detailed architecture, endpoint contracts, data flow, and constraints.
3. `app/main.py` – app factory and router wiring.
4. `app/api/v1/endpoints/locate.py` – main user-facing endpoint.
5. `app/services/geolocate_service.py` – core geolocalization logic skeleton.
6. `app/services/embedding_service.py` – embedding backend abstraction.
7. `app/clients/qdrant_client.py` & `app/clients/sentinelhub_client.py` – vector DB & satellite API integration.

For changes to the schema or DB, also read:

* `app/models/*.py`
* `app/db/init_db.py`

---

## 4. Coding Conventions

* **Language:** Python 3.11+
* **Framework:** FastAPI
* **Style:** PEP 8, type hints everywhere.
* **Architecture:**

  * Do **not** put heavy logic in route handlers.
  * Business logic belongs in `services/`.
  * External API calls belong in `clients/`.
  * Shared data shapes live in `schemas/`.

### Async / I/O

* Use async for I/O:

  * `AsyncSession` for DB.
  * `AsyncQdrantClient` for Qdrant.
  * Any HTTP clients should be async (e.g., `httpx.AsyncClient`).

### Dependencies

* Only add new dependencies if necessary.
* If you add one:

  * Update `pyproject.toml` or `requirements.txt`.
  * Add a note in `README.md` under “Tech Stack” or “Dependencies”.
* Avoid speculative dependencies (e.g., large frameworks for trivial tasks).

### Error handling

* Prefer explicit exception types over bare `Exception`.
* API errors:

  * Translate to `fastapi.HTTPException` in the route handler layer.
* Services should raise domain-specific errors where appropriate (e.g., `NoCandidatesFoundError`).

---

## 5. Suggested Agent Roles

These roles are *suggested* for multi-agent setups (e.g. Cursor 2.0 multi-agents). You can configure them based on this.

### 5.1 Backend API Agent

**Scope**

* `app/api/`
* `app/schemas/`
* `app/core/`
* `tests/test_health.py`
* `tests/test_locate_endpoint.py`

**Tasks**

* Implement and refine FastAPI endpoints.
* Ensure request/response models match `SPEC.md`.
* Add validation & error handling in endpoints (thin controller style).
* Keep endpoints small; call `services` for real work.

**Guidelines**

* Do not embed heavy logic in handlers.
* Don’t bypass services to talk directly to clients (Qdrant, Sentinel, etc.) from routes.

---

### 5.2 Geolocalization / ML Agent

**Scope**

* `app/services/embedding_service.py`
* `app/services/geolocate_service.py`
* `app/services/satellite_indexer_service.py`
* `app/clients/qdrant_client.py`
* `app/clients/sentinelhub_client.py`
* `app/utils/geo.py`
* Potential `app/services/reverse_geocode_service.py` if added

**Tasks**

* Implement real embedding backends:

  * Load cross-view model (TransGeo / LPN / UAV model).
  * Provide `embed_drone_image` and `embed_sat_tile`.
* Improve geolocalization logic:

  * Better candidate scoring and confidence calibration.
  * Feature matching / refinement (OpenCV) if needed.
* Improve satellite ingestion:

  * Real AOI grid for TH/KH.
  * Proper Sentinel Hub evalscripts & metadata handling.
* Ensure Qdrant schema and queries match model vector dimensions and payload design.

**Guidelines**

* Encapsulate model-specific code inside embedding backend classes.
* Keep GPU/CPU handling centralized in embedding backend.
* Don’t hardcode secrets; everything must come from `Settings`.

---

### 5.3 Data / DB Agent

**Scope**

* `app/models/`
* `app/db/`
* DB-related scripts (migrations if added)
* `SPEC.md` data model sections

**Tasks**

* Keep SQLAlchemy models aligned with the spec.
* Manage schema changes (new fields/tables).
* Ensure relationships and indices make sense.
* Hook up future migrations (Alembic) if needed.

**Guidelines**

* Changing table structures is allowed **only** if:

  * `SPEC.md` is updated accordingly.
  * `init_db` or migration scripts are updated.
* Keep model definitions minimal and explicit.

---

### 5.4 Infra / Tooling Agent

**Scope**

* `scripts/`
* CI/CD config (if added)
* Docker / docker-compose (if added)
* `.cursor/rules/` (if extended)

**Tasks**

* Improve DX (developer experience) and automation.
* Scripts for:

  * Running full stack (DB + Qdrant + API).
  * Running ingestion and evaluation.
* Maintain `.cursor/rules` when you add more module-specific rules.

**Guidelines**

* Don’t mix infra logic into business code.
* Prefer small, focused scripts.

---

## 6. Important Contracts & Invariants

Agents must **not** break the following without updating `SPEC.md` and tests:

1. **Locate endpoint contract**

   * `POST /v1/locate/`:

     * Accepts a single image as `file` in `multipart/form-data`.
     * Returns `LocatePredictionResponse` shape defined in `app/schemas/locate.py`.

2. **EmbeddingBackend protocol**

   * Must provide:

     * `name: str`
     * `vector_dim: int`
     * `embed_drone_image(image: PIL.Image) -> np.ndarray`
     * `embed_sat_tile(image: PIL.Image) -> np.ndarray`
   * `Settings.embedding_vector_dim` must match the actual backend vector length.

3. **Qdrant collection: `sat_tiles`**

   * Vectors of length = `Settings.embedding_vector_dim`.
   * Payload keys must at least include:

     * `tile_id`, `lat_center`, `lng_center`, `bbox`, `captured_at`, `provider`, `region`, `cloud_coverage`, `resolution_m`.

4. **DB models**

   * `Prediction` must store:

     * `upload_id`, `latitude`, `longitude`, `confidence`,
       `estimated_error_m`, `tile_id`, `sat_captured_at`, `model_name`, `created_at`.

---

## 7. How Agents Should Use the Spec

* Treat `SPEC.md` as the **source of truth** for architecture and behavior.
* When adding a feature:

  * Check if it fits the existing architecture.
  * Extend `SPEC.md` if the behavior/contract changes.
* When refactoring:

  * Keep public API contract unchanged, or update `SPEC.md` + tests.

If you (agent) are unsure about an ambiguous requirement:

* Prefer leaving a **TODO comment** in the code with a short explanation.
* Avoid guessing external protocols (e.g., Sentinel Hub, Qdrant); keep those isolated behind client wrappers.

---

## 8. What NOT to Do

* Do not:

  * Put heavy logic in `app/api/...` handlers.
  * Hardcode secrets or credentials.
  * Depend directly on 3rd party APIs from multiple places (always go through `clients/`).
  * Change public API shapes without updating:

    * `app/schemas/`
    * `SPEC.md`
    * Any existing tests.

* Avoid:

  * Large, monolithic functions.
  * Global state for models unless it’s deliberate and well-wrapped (e.g., lazy-loaded singleton in embedding backend).

---

## 9. Quick Reference

**Main flows**

* **Locate image**

  * `app/api/v1/endpoints/locate.py`
  * `app/services/geolocate_service.py`
  * `app/services/embedding_service.py`
  * `app/clients/qdrant_client.py`
  * `app/clients/geocoding_client.py` (optional)

* **Satellite ingest**

  * `scripts/index_satellite_tiles.py`
  * `app/services/satellite_indexer_service.py`
  * `app/clients/sentinelhub_client.py`
  * `app/clients/qdrant_client.py`
  * `app/utils/geo.py`

**Config**

* `app/core/config.py` – all environment-driven settings.

**Docs**

* `README.md` – setup + basic overview.
* `SPEC.md` – detailed spec, API contracts, data models.

Agents should keep these documents in sync with the implemented code.