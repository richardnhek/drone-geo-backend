Here you go, sir — a **FastAPI project skeleton** you can drop straight into Cursor and start filling in.

The structure follows current FastAPI best practices (modular app, routers, service layer) and Qdrant/Sentinel Hub usage patterns.

Copy–paste friendly, all in Markdown.

---

# 1. Folder / file layout

```text
geo_localizer/
  app/
    __init__.py
    main.py

    core/
      __init__.py
      config.py
      logging.py

    api/
      __init__.py
      deps.py
      v1/
        __init__.py
        router.py
        endpoints/
          __init__.py
          health.py
          locate.py
          admin.py

    schemas/
      __init__.py
      common.py
      locate.py
      prediction.py
      satellite.py

    models/
      __init__.py
      base.py
      user.py
      upload.py
      prediction.py
      sat_scene.py

    db/
      __init__.py
      session.py
      init_db.py

    clients/
      __init__.py
      qdrant_client.py
      sentinelhub_client.py
      storage_client.py
      geocoding_client.py

    services/
      __init__.py
      embedding_service.py
      geolocate_service.py
      satellite_indexer_service.py
      reverse_geocode_service.py

    utils/
      __init__.py
      ids.py
      images.py
      geo.py
      time.py

  scripts/
    index_satellite_tiles.py

  tests/
    __init__.py
    test_health.py
    test_locate_endpoint.py

  pyproject.toml        # or requirements.txt if you prefer
  .env.example
  README.md
```

---

# 2. `pyproject.toml` (or requirements)

Minimal `pyproject.toml` skeleton:

```toml
[project]
name = "geo-localizer"
version = "0.1.0"
description = "Drone-to-satellite geolocalization backend (FastAPI + Qdrant + Sentinel Hub)"
requires-python = ">=3.11"

dependencies = [
  "fastapi",
  "uvicorn[standard]",
  "pydantic>=2",
  "pydantic-settings",
  "sqlalchemy>=2",
  "alembic",
  "psycopg2-binary",
  "qdrant-client",
  "sentinelhub",
  "numpy",
  "pillow",
  "opencv-python-headless",
  "torch",
  "python-multipart",
  "httpx",
  "python-dotenv",
  "loguru"
]

[project.optional-dependencies]
dev = [
  "pytest",
  "pytest-asyncio",
  "ruff",
  "black"
]

[tool.uvicorn]
factory = true
```

If you prefer `requirements.txt`:

```txt
fastapi
uvicorn[standard]
pydantic>=2
pydantic-settings
sqlalchemy>=2
alembic
psycopg2-binary
qdrant-client
sentinelhub
numpy
pillow
opencv-python-headless
torch
python-multipart
httpx
python-dotenv
loguru
pytest
pytest-asyncio
ruff
black
```

---

# 3. Core config & app entrypoint

## `app/core/config.py`

```python
from __future__ import annotations

from functools import lru_cache
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    # App
    app_name: str = "Geo Localizer"
    api_v1_prefix: str = "/v1"
    debug: bool = False

    # DB
    database_url: str = "postgresql+psycopg2://user:password@localhost:5432/geo_localizer"

    # Qdrant
    qdrant_host: str = "localhost"
    qdrant_port: int = 6333
    qdrant_use_https: bool = False
    qdrant_api_key: str | None = None
    qdrant_collection_sat_tiles: str = "sat_tiles"

    # Sentinel Hub
    sentinelhub_client_id: str | None = None
    sentinelhub_client_secret: str | None = None
    sentinelhub_instance_id: str | None = None  # optional, depending on auth style

    # Storage (S3 / GCS / etc.)
    storage_endpoint: str | None = None
    storage_bucket: str | None = None
    storage_access_key: str | None = None
    storage_secret_key: str | None = None

    # Geocoding (Google / other)
    geocoding_api_key: str | None = None

    # Embedding / model
    embedding_model_name: str = "transgeo"  # or "lpn", etc.
    embedding_vector_dim: int = 512  # align with chosen model

    # Satellite ingest
    sat_region_codes: list[str] = ["KH", "TH"]
    sat_max_cloud_coverage: float = 20.0
    sat_max_capture_age_days: int = 30

    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"


@lru_cache(maxsize=1)
def get_settings() -> Settings:
    """
    Cached settings accessor for dependency injection.
    """
    return Settings()
```

---

## `app/core/logging.py`

```python
from __future__ import annotations

import logging
from logging.config import dictConfig

from loguru import logger


LOGGING_CONFIG = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "basic": {
            "format": "%(asctime)s | %(levelname)s | %(name)s | %(message)s",
        }
    },
    "handlers": {
        "default": {
            "class": "logging.StreamHandler",
            "formatter": "basic",
        }
    },
    "loggers": {
        "uvicorn.error": {"handlers": ["default"], "level": "INFO"},
        "uvicorn.access": {"handlers": ["default"], "level": "INFO"},
        "app": {"handlers": ["default"], "level": "INFO"},
    },
}


def setup_logging() -> None:
    """
    Configure standard logging & bridge loguru if desired.
    """
    dictConfig(LOGGING_CONFIG)
    logger.info("Logging configured")
```

---

## `app/main.py`

```python
from __future__ import annotations

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.core.config import get_settings
from app.core.logging import setup_logging
from app.api.v1.router import api_router as api_v1_router


def create_app() -> FastAPI:
    """
    FastAPI application factory.

    This is uvicorn's entrypoint: `uvicorn app.main:create_app --factory`
    """
    settings = get_settings()
    setup_logging()

    app = FastAPI(
        title=settings.app_name,
        debug=settings.debug,
        version="0.1.0",
    )

    # CORS configuration (adjust for your needs)
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["*"],
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )

    # Include versioned API router
    app.include_router(api_v1_router, prefix=settings.api_v1_prefix)

    return app
```

---

# 4. API layer

## `app/api/__init__.py`

```python
from __future__ import annotations
```

## `app/api/deps.py`

```python
from __future__ import annotations

from collections.abc import AsyncGenerator

from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.config import get_settings, Settings
from app.db.session import async_session_factory
from app.clients.qdrant_client import get_qdrant_client
from qdrant_client import AsyncQdrantClient


async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """
    FastAPI dependency that yields an AsyncSession.
    """
    async with async_session_factory() as session:
        yield session


def get_settings_dep() -> Settings:
    """
    Dependency wrapper for Settings, to avoid direct import in handlers.
    """
    return get_settings()


async def get_qdrant_dep() -> AsyncGenerator[AsyncQdrantClient, None]:
    """
    Dependency that yields a Qdrant Async client.
    """
    client = get_qdrant_client()
    try:
        yield client
    finally:
        # Optional: close if needed
        await client.close()
```

> Note: We’re using async Qdrant client as recommended for FastAPI / async workflows.

---

## `app/api/v1/router.py`

```python
from __future__ import annotations

from fastapi import APIRouter

from app.api.v1.endpoints import health, locate, admin

api_router = APIRouter()

api_router.include_router(health.router, prefix="/health", tags=["health"])
api_router.include_router(locate.router, prefix="/locate", tags=["locate"])
api_router.include_router(admin.router, prefix="/admin", tags=["admin"])
```

---

## `app/api/v1/endpoints/health.py`

```python
from __future__ import annotations

from fastapi import APIRouter

from app.schemas.common import HealthResponse

router = APIRouter()


@router.get("/", response_model=HealthResponse)
async def get_health() -> HealthResponse:
    """
    Basic healthcheck endpoint.
    """
    # In a real implementation, you might probe DB, Qdrant, models, etc.
    return HealthResponse(status="ok")
```

---

## `app/api/v1/endpoints/locate.py`

```python
from __future__ import annotations

from fastapi import APIRouter, Depends, File, HTTPException, UploadFile, status
from sqlalchemy.ext.asyncio import AsyncSession
from qdrant_client import AsyncQdrantClient

from app.api.deps import get_db, get_qdrant_dep, get_settings_dep
from app.core.config import Settings
from app.schemas.locate import LocateQueryParams, LocatePredictionResponse
from app.services.geolocate_service import GeolocateService


router = APIRouter()


@router.post(
    "/",
    status_code=status.HTTP_200_OK,
    response_model=LocatePredictionResponse,
)
async def locate_image(
    file: UploadFile = File(...),
    query_params: LocateQueryParams = Depends(),
    db: AsyncSession = Depends(get_db),
    qdrant: AsyncQdrantClient = Depends(get_qdrant_dep),
    settings: Settings = Depends(get_settings_dep),
) -> LocatePredictionResponse:
    """
    Accept a drone/airborne RGB image and return estimated location.

    - Reads the image file into bytes.
    - Passes it to GeolocateService.
    - Returns prediction, confidence, and satellite metadata.
    """
    if file.content_type not in ("image/jpeg", "image/png"):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Unsupported image type. Only JPEG and PNG are allowed.",
        )

    image_bytes = await file.read()

    service = GeolocateService(
        db_session=db,
        qdrant_client=qdrant,
        settings=settings,
    )
    try:
        prediction = await service.locate_image(
            image_bytes=image_bytes,
            query_params=query_params,
        )
    except Exception as exc:  # refine to explicit error classes later
        # In real code, log and wrap gracefully
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail=f"Failed to locate image: {exc}",
        ) from exc

    return prediction
```

---

## `app/api/v1/endpoints/admin.py`

```python
from __future__ import annotations

from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession

from app.api.deps import get_db
from app.schemas.satellite import SatelliteIndexStatsResponse
from app.services.satellite_indexer_service import SatelliteIndexerService

router = APIRouter()


@router.post("/ingest", response_model=SatelliteIndexStatsResponse)
async def trigger_satellite_ingest(
    db: AsyncSession = Depends(get_db),
) -> SatelliteIndexStatsResponse:
    """
    Trigger ingestion/indexing of the latest satellite tiles for configured AOIs.

    This is a manual trigger; normally you would run the same logic as a scheduled job
    (e.g., via CLI script or cron).
    """
    svc = SatelliteIndexerService(db_session=db)
    stats = await svc.ingest_latest_tiles()
    return stats
```

---

# 5. Schemas (Pydantic models)

## `app/schemas/common.py`

```python
from __future__ import annotations

from pydantic import BaseModel


class HealthResponse(BaseModel):
    status: str = "ok"
```

---

## `app/schemas/locate.py`

```python
from __future__ import annotations

from datetime import date
from typing import Literal

from pydantic import BaseModel, Field


RegionCode = Literal["KH", "TH", "AUTO"]


class LocateQueryParams(BaseModel):
    """
    Query parameters accepted by /v1/locate.
    Parsed by FastAPI via Depends().

    Examples:
    - region_hint=KH
    - max_candidates=10
    - max_capture_age_days=30
    """

    region_hint: RegionCode = Field(
        default="AUTO",
        description="Optional hint for region (KH / TH / AUTO).",
    )
    max_candidates: int = Field(
        default=10,
        ge=1,
        le=50,
        description="Number of top candidate tiles to retrieve from vector DB.",
    )
    max_capture_age_days: int = Field(
        default=30,
        ge=1,
        le=365,
        description="Maximum age of satellite imagery in days.",
    )
    min_capture_date: date | None = Field(
        default=None,
        description="Optional minimum satellite capture date to filter tiles.",
    )


class SatelliteMetadata(BaseModel):
    provider: str
    captured_at: str
    resolution_m: float
    tile_id: str
    region: str


class ReverseGeocodeResult(BaseModel):
    provider: str | None = None
    country: str | None = None
    region: str | None = None
    place: str | None = None
    formatted_address: str | None = None


class CandidateTile(BaseModel):
    tile_id: str
    latitude: float
    longitude: float
    score: float


class PredictionPayload(BaseModel):
    latitude: float
    longitude: float
    confidence: float
    estimated_error_m: float
    satellite: SatelliteMetadata
    reverse_geocode: ReverseGeocodeResult | None = None
    candidates: list[CandidateTile] = []


class LocatePredictionResponse(BaseModel):
    request_id: str
    status: str = "success"
    prediction: PredictionPayload
```

---

## `app/schemas/prediction.py`

```python
from __future__ import annotations

from datetime import datetime

from pydantic import BaseModel, Field


class PredictionDBSchema(BaseModel):
    id: str
    upload_id: str
    latitude: float
    longitude: float
    confidence: float
    estimated_error_m: float
    tile_id: str
    sat_captured_at: datetime
    model_name: str
    created_at: datetime

    class Config:
        from_attributes = True
```

---

## `app/schemas/satellite.py`

```python
from __future__ import annotations

from datetime import datetime

from pydantic import BaseModel


class SatelliteIndexStatsResponse(BaseModel):
    region: str
    tiles_indexed: int
    scenes_processed: int
    started_at: datetime
    finished_at: datetime
```

---

# 6. DB layer (SQLAlchemy)

## `app/models/base.py`

```python
from __future__ import annotations

from typing import Any

from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from sqlalchemy import MetaData


convention = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}


metadata = MetaData(naming_convention=convention)


class Base(DeclarativeBase):
    metadata = metadata

    id: Mapped[str] = mapped_column(primary_key=True)

    def to_dict(self) -> dict[str, Any]:
        return {c.key: getattr(self, c.key) for c in self.__table__.columns}
```

---

## `app/models/user.py`

```python
from __future__ import annotations

from datetime import datetime

from sqlalchemy import String, DateTime
from sqlalchemy.orm import Mapped, mapped_column

from app.models.base import Base


class User(Base):
    __tablename__ = "users"

    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    name: Mapped[str] = mapped_column(String(255))
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True))
```

---

## `app/models/upload.py`

```python
from __future__ import annotations

from datetime import datetime

from sqlalchemy import DateTime, ForeignKey, String
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.models.base import Base


class Upload(Base):
    __tablename__ = "uploads"

    user_id: Mapped[str | None] = mapped_column(
        String,
        ForeignKey("users.id", ondelete="SET NULL"),
        nullable=True,
    )
    image_url: Mapped[str] = mapped_column(String(1024))
    region_hint: Mapped[str] = mapped_column(String(8))
    status: Mapped[str] = mapped_column(String(32), default="DONE")
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True))

    prediction: Mapped["Prediction"] = relationship(
        "Prediction",
        back_populates="upload",
        uselist=False,
    )
```

---

## `app/models/prediction.py`

```python
from __future__ import annotations

from datetime import datetime

from sqlalchemy import DateTime, Float, ForeignKey, String
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.models.base import Base


class Prediction(Base):
    __tablename__ = "predictions"

    upload_id: Mapped[str] = mapped_column(
        String,
        ForeignKey("uploads.id", ondelete="CASCADE"),
    )
    latitude: Mapped[float] = mapped_column(Float)
    longitude: Mapped[float] = mapped_column(Float)
    confidence: Mapped[float] = mapped_column(Float)
    estimated_error_m: Mapped[float] = mapped_column(Float)
    tile_id: Mapped[str] = mapped_column(String(255))
    sat_captured_at: Mapped[datetime] = mapped_column(DateTime(timezone=True))
    model_name: Mapped[str] = mapped_column(String(128))
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True))

    upload: Mapped["Upload"] = relationship("Upload", back_populates="prediction")
```

---

## `app/models/sat_scene.py`

```python
from __future__ import annotations

from datetime import datetime

from sqlalchemy import DateTime, Float, String
from sqlalchemy.orm import Mapped, mapped_column

from app.models.base import Base


class SatScene(Base):
    """
    Represents a satellite scene or product (e.g., Sentinel-2 acquisition).
    """

    __tablename__ = "sat_scenes"

    provider: Mapped[str] = mapped_column(String(64))
    captured_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), index=True)
    region: Mapped[str] = mapped_column(String(8), index=True)
    cloud_coverage: Mapped[float] = mapped_column(Float)
    indexed: Mapped[bool] = mapped_column(default=False)
```

---

## `app/db/session.py`

```python
from __future__ import annotations

from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
from sqlalchemy.orm import sessionmaker

from app.core.config import get_settings

settings = get_settings()

engine = create_async_engine(
    settings.database_url.replace("postgresql+psycopg2", "postgresql+asyncpg"),
    echo=settings.debug,
    future=True,
)

async_session_factory = sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False,
)
```

---

## `app/db/init_db.py`

```python
from __future__ import annotations

import asyncio

from app.db.session import engine
from app.models.base import Base


async def init_db() -> None:
    """
    Create all tables. Typically called from a CLI script or migration setup.
    """
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)


if __name__ == "__main__":
    asyncio.run(init_db())
```

---

# 7. Qdrant client wrapper

## `app/clients/qdrant_client.py`

```python
from __future__ import annotations

from functools import lru_cache
from typing import Any

from qdrant_client import AsyncQdrantClient
from qdrant_client.http.models import PointStruct, Filter, FieldCondition, MatchAny, Range

from app.core.config import get_settings


@lru_cache(maxsize=1)
def get_qdrant_client() -> AsyncQdrantClient:
    """
    Create a singleton AsyncQdrantClient.

    Qdrant is used as vector DB for satellite tiles. 
    """
    settings = get_settings()
    client = AsyncQdrantClient(
        host=settings.qdrant_host,
        port=settings.qdrant_port,
        https=settings.qdrant_use_https,
        api_key=settings.qdrant_api_key,
    )
    return client


async def ensure_sat_tiles_collection(
    client: AsyncQdrantClient | None = None,
) -> None:
    """
    Ensure that the satellite tiles collection exists with the correct schema.

    Should be called at startup or from an admin script.
    """
    from qdrant_client.http.models import Distance, VectorParams, CollectionStatus

    if client is None:
        client = get_qdrant_client()

    settings = get_settings()
    collection_name = settings.qdrant_collection_sat_tiles

    collections = await client.get_collections()
    existing_names = {c.name for c in collections.collections or []}
    if collection_name in existing_names:
        info = await client.get_collection(collection_name)
        if info.status != CollectionStatus.GREEN:
            # Add logging / handling as needed
            return
        return

    await client.create_collection(
        collection_name=collection_name,
        vectors_config=VectorParams(
            size=settings.embedding_vector_dim,
            distance=Distance.COSINE,
        ),
    )


async def search_sat_tiles(
    query_vector: list[float],
    top_k: int,
    regions: list[str],
    min_capture_iso: str | None,
    max_cloud_coverage: float | None,
    client: AsyncQdrantClient | None = None,
) -> list[Any]:
    """
    Perform a similarity search over satellite tiles collection with payload filters.
    """
    if client is None:
        client = get_qdrant_client()

    settings = get_settings()
    collection_name = settings.qdrant_collection_sat_tiles

    must_conditions: list[Any] = []
    if regions:
        must_conditions.append(
            FieldCondition(
                key="region",
                match=MatchAny(any=regions),
            )
        )
    if min_capture_iso is not None:
        must_conditions.append(
            FieldCondition(
                key="captured_at",
                range=Range(gte=min_capture_iso),
            )
        )
    if max_cloud_coverage is not None:
        must_conditions.append(
            FieldCondition(
                key="cloud_coverage",
                range=Range(lte=max_cloud_coverage),
            )
        )

    qfilter = Filter(must=must_conditions) if must_conditions else None

    hits = await client.search(
        collection_name=collection_name,
        query_vector=query_vector,
        limit=top_k,
        query_filter=qfilter,
        with_payload=True,
    )
    return hits


async def upsert_sat_tiles(
    points: list[PointStruct],
    client: AsyncQdrantClient | None = None,
) -> None:
    """
    Upsert a batch of satellite tiles into Qdrant.
    """
    if client is None:
        client = get_qdrant_client()

    settings = get_settings()
    await client.upsert(
        collection_name=settings.qdrant_collection_sat_tiles,
        points=points,
        wait=True,
    )
```

---

# 8. Sentinel Hub client wrapper

## `app/clients/sentinelhub_client.py`

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import date, datetime
from typing import Any

import numpy as np
from sentinelhub import (
    SHConfig,
    SentinelHubRequest,
    DataCollection,
    MimeType,
    BBox,
    CRS,
)

from app.core.config import get_settings


@dataclass
class SentinelTile:
    image: np.ndarray
    bbox: BBox
    captured_at: datetime
    provider: str
    region: str
    cloud_coverage: float | None = None


def build_sh_config() -> SHConfig:
    """
    Configure sentinelhub-py client with credentials. 
    """
    settings = get_settings()
    config = SHConfig()
    if settings.sentinelhub_client_id:
        config.sh_client_id = settings.sentinelhub_client_id
    if settings.sentinelhub_client_secret:
        config.sh_client_secret = settings.sentinelhub_client_secret
    if settings.sentinelhub_instance_id:
        config.instance_id = settings.sentinelhub_instance_id
    return config


def request_truecolor_tile(
    bbox: BBox,
    time_interval: tuple[date, date],
    config: SHConfig | None = None,
) -> SentinelTile:
    """
    Request a true-color PNG tile for given bounding box and time interval.

    This is a sync helper used by the satellite indexer service.
    """
    if config is None:
        config = build_sh_config()

    # EVALSCRIPT and details will be filled in later by implementation
    evalscript = """
    // TODO: add actual Sentinel Hub evalscript for true color RGB
    """

    request = SentinelHubRequest(
        evalscript=evalscript,
        input_data=[
            SentinelHubRequest.input_data(
                data_collection=DataCollection.SENTINEL2_L2A,
                time_interval=time_interval,
            )
        ],
        responses=[
            SentinelHubRequest.output_response("default", MimeType.PNG),
        ],
        bbox=bbox,
        size=(512, 512),
        config=config,
    )

    # This call will return data; error handling omitted in skeleton
    response_data = request.get_data()
    image = response_data[0]

    tile = SentinelTile(
        image=image,
        bbox=bbox,
        captured_at=datetime.utcnow(),  # TODO: replace with actual timestamp from response
        provider="sentinel2",
        region="KH",  # TODO: derive from bbox or AOI
        cloud_coverage=None,  # TODO: set from metadata
    )
    return tile
```

---

# 9. Storage & geocoding clients (stubs)

## `app/clients/storage_client.py`

```python
from __future__ import annotations

from typing import Protocol


class StorageClient(Protocol):
    async def upload_bytes(
        self,
        data: bytes,
        key: str,
        content_type: str,
    ) -> str:
        """
        Upload binary data and return public URL or signed URL.
        """
        raise NotImplementedError


class DummyStorageClient:
    """
    Placeholder storage client; replace with S3/GCS implementation.
    """

    async def upload_bytes(
        self,
        data: bytes,
        key: str,
        content_type: str,
    ) -> str:
        return f"https://example.com/{key}"


def get_storage_client() -> StorageClient:
    """
    Factory for storage client; can switch based on settings.
    """
    return DummyStorageClient()
```

---

## `app/clients/geocoding_client.py`

```python
from __future__ import annotations

from typing import Protocol

from app.schemas.locate import ReverseGeocodeResult


class GeocodingClient(Protocol):
    async def reverse_geocode(
        self,
        lat: float,
        lng: float,
    ) -> ReverseGeocodeResult | None:
        raise NotImplementedError


class DummyGeocodingClient:
    async def reverse_geocode(
        self,
        lat: float,
        lng: float,
    ) -> ReverseGeocodeResult | None:
        return None


def get_geocoding_client() -> GeocodingClient:
    """
    Factory for geocoding client (Google, etc).
    """
    return DummyGeocodingClient()
```

---

# 10. Services: Embedding & Geolocate

## `app/services/embedding_service.py`

```python
from __future__ import annotations

from typing import Protocol

import numpy as np
import torch
from PIL import Image

from app.core.config import get_settings


class EmbeddingBackend(Protocol):
    name: str
    vector_dim: int

    def embed_drone_image(self, image: Image.Image) -> np.ndarray: ...
    def embed_sat_tile(self, image: Image.Image) -> np.ndarray: ...


class DummyEmbeddingBackend:
    """
    Placeholder backend that returns random vectors.
    Replace with TransGeo/LPN/UAV model implementation.
    """

    name: str = "dummy"
    vector_dim: int = 512

    def __init__(self) -> None:
        self._rng = np.random.default_rng(42)

    def embed_drone_image(self, image: Image.Image) -> np.ndarray:
        return self._rng.normal(size=self.vector_dim).astype("float32")

    def embed_sat_tile(self, image: Image.Image) -> np.ndarray:
        return self._rng.normal(size=self.vector_dim).astype("float32")


def get_embedding_backend() -> EmbeddingBackend:
    """
    Factory that returns an embedding backend instance based on settings.

    Later you can plug in TransGeo or other cross-view models here.
    """
    settings = get_settings()
    # TODO: branch on settings.embedding_model_name
    # if settings.embedding_model_name == "transgeo": return TransGeoBackend(...)
    return DummyEmbeddingBackend()
```

---

## `app/services/geolocate_service.py`

```python
from __future__ import annotations

import base64
from dataclasses import dataclass
from datetime import datetime, timedelta

from PIL import Image
import numpy as np
from sqlalchemy.ext.asyncio import AsyncSession
from qdrant_client import AsyncQdrantClient

from app.core.config import Settings
from app.schemas.locate import (
    LocateQueryParams,
    LocatePredictionResponse,
    PredictionPayload,
    SatelliteMetadata,
    CandidateTile,
)
from app.schemas.locate import ReverseGeocodeResult
from app.services.embedding_service import get_embedding_backend
from app.clients.qdrant_client import search_sat_tiles
from app.clients.storage_client import get_storage_client
from app.clients.geocoding_client import get_geocoding_client
from app.utils.ids import generate_request_id
from app.utils.time import utc_now


@dataclass
class GeolocateService:
    """
    High-level service for:

    - Preprocessing image bytes
    - Embedding drone image
    - Querying Qdrant for nearest satellite tiles
    - Computing final lat/lng & confidence
    - Persisting predictions (not implemented in skeleton)
    """

    db_session: AsyncSession
    qdrant_client: AsyncQdrantClient
    settings: Settings

    async def locate_image(
        self,
        image_bytes: bytes,
        query_params: LocateQueryParams,
    ) -> LocatePredictionResponse:
        """
        Main entrypoint called by the /v1/locate endpoint.

        Steps (to be implemented):

        1. Decode bytes → PIL image.
        2. Optionally upload to storage and create an Upload row.
        3. Compute embedding for drone image.
        4. Query vector DB for top-k satellite tile candidates.
        5. Optionally refine with feature matching.
        6. Build prediction payload and store Prediction row.
        """
        request_id = generate_request_id()
        now = utc_now()

        # 1. Decode image
        image = Image.open(
            # FastAPI UploadFile.read() gives bytes already
            io.BytesIO(image_bytes)  # type: ignore[name-defined]
        ).convert("RGB")

        # 2. Embedding
        backend = get_embedding_backend()
        embedding = backend.embed_drone_image(image)
        embedding_list = embedding.tolist()

        # 3. Vector search
        regions = (
            [query_params.region_hint]
            if query_params.region_hint in ("KH", "TH")
            else self.settings.sat_region_codes
        )

        min_capture_iso = None
        if query_params.min_capture_date:
            min_capture_iso = query_params.min_capture_date.isoformat()
        else:
            min_capture_iso = (
                now.date() - timedelta(days=query_params.max_capture_age_days)
            ).isoformat()

        hits = await search_sat_tiles(
            query_vector=embedding_list,
            top_k=query_params.max_candidates,
            regions=regions,
            min_capture_iso=min_capture_iso,
            max_cloud_coverage=self.settings.sat_max_cloud_coverage,
            client=self.qdrant_client,
        )

        # 4. Translate hits into candidates (no refinement yet)
        candidates: list[CandidateTile] = []
        for hit in hits:
            payload = hit.payload or {}
            candidates.append(
                CandidateTile(
                    tile_id=str(payload.get("tile_id") or hit.id),
                    latitude=payload.get("lat_center", 0.0),
                    longitude=payload.get("lng_center", 0.0),
                    score=float(hit.score or 0.0),
                )
            )

        # 5. Compute "best" candidate (placeholder: top-1)
        if not candidates:
            # In real code, raise a domain error
            raise RuntimeError("No candidate tiles found")

        best = candidates[0]
        sat_meta = SatelliteMetadata(
            provider=str(hits[0].payload.get("provider", "unknown")),
            captured_at=str(hits[0].payload.get("captured_at", "")),
            resolution_m=float(hits[0].payload.get("resolution_m", 10.0)),
            tile_id=best.tile_id,
            region=str(hits[0].payload.get("region", "unknown")),
        )

        confidence = float(best.score)  # TODO: calibrate
        estimated_error_m = 300.0  # TODO: derive from confidence & tile size

        # 6. Reverse geocode
        geocoding_client = get_geocoding_client()
        reverse_geo: ReverseGeocodeResult | None = await geocoding_client.reverse_geocode(
            lat=best.latitude,
            lng=best.longitude,
        )

        prediction_payload = PredictionPayload(
            latitude=best.latitude,
            longitude=best.longitude,
            confidence=confidence,
            estimated_error_m=estimated_error_m,
            satellite=sat_meta,
            reverse_geocode=reverse_geo,
            candidates=candidates,
        )

        response = LocatePredictionResponse(
            request_id=request_id,
            status="success",
            prediction=prediction_payload,
        )
        return response
```

> Note: I intentionally left core logic as placeholders / TODOs (`estimated_error_m`, feature matching) so Cursor/your devs can implement them cleanly.

---

# 11. Satellite indexer service

## `app/services/satellite_indexer_service.py`

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timedelta
from typing import Any

import numpy as np
from qdrant_client.http.models import PointStruct
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.config import get_settings
from app.clients.qdrant_client import upsert_sat_tiles
from app.clients.sentinelhub_client import (
    build_sh_config,
    request_truecolor_tile,
    SentinelTile,
)
from app.services.embedding_service import get_embedding_backend
from app.utils.geo import build_aoi_grid
from app.schemas.satellite import SatelliteIndexStatsResponse
from app.utils.time import utc_now


@dataclass
class SatelliteIndexerService:
    """
    Service responsible for:

    - Discovering latest satellite imagery over AOIs
    - Requesting tile images from Sentinel Hub
    - Embedding tiles and upserting to Qdrant
    - Marking scenes as indexed in DB (not fully implemented yet)
    """

    db_session: AsyncSession

    async def ingest_latest_tiles(self) -> SatelliteIndexStatsResponse:
        """
        Main entrypoint for ingestion, called from admin endpoint or scripts.

        Steps (to be implemented):

        1. Build AOI grid for configured regions.
        2. For each cell, request latest imagery via Sentinel Hub Process API.
        3. Compute embeddings for tiles.
        4. Upsert into Qdrant.
        5. Store/update SatScene rows for bookkeeping.
        """
        settings = get_settings()
        started_at = utc_now()

        # 1. Build AOI grid (placeholder stub)
        aoi_cells = build_aoi_grid(settings.sat_region_codes)

        sh_config = build_sh_config()
        backend = get_embedding_backend()

        points: list[PointStruct] = []
        scenes_processed = 0
        tiles_indexed = 0

        # Time window for acquisition
        end_date = started_at.date()
        start_date = end_date - timedelta(days=settings.sat_max_capture_age_days)

        for cell in aoi_cells:
            # 2. Request imagery
            tile: SentinelTile = request_truecolor_tile(
                bbox=cell.bbox,
                time_interval=(start_date, end_date),
                config=sh_config,
            )
            scenes_processed += 1

            # 3. Embed
            pil_image = tile.to_pil() if hasattr(tile, "to_pil") else None  # TODO
            if pil_image is None:
                continue

            vec = backend.embed_sat_tile(pil_image).astype("float32")
            vec_list = vec.tolist()

            # 4. Build Qdrant point
            payload: dict[str, Any] = {
                "tile_id": f"{tile.region}_{tile.captured_at.isoformat()}_{tiles_indexed}",
                "lat_center": float(tile.bbox.center[1]),  # depending on BBox layout
                "lng_center": float(tile.bbox.center[0]),
                "bbox": list(tile.bbox),
                "captured_at": tile.captured_at.isoformat(),
                "provider": tile.provider,
                "region": tile.region,
                "cloud_coverage": tile.cloud_coverage,
                "resolution_m": 10.0,  # Sentinel-2
            }

            points.append(
                PointStruct(
                    id=payload["tile_id"],
                    vector=vec_list,
                    payload=payload,
                )
            )
            tiles_indexed += 1

        # 5. Upsert batch
        if points:
            await upsert_sat_tiles(points=points)

        finished_at = utc_now()
        return SatelliteIndexStatsResponse(
            region=",".join(settings.sat_region_codes),
            tiles_indexed=tiles_indexed,
            scenes_processed=scenes_processed,
            started_at=started_at,
            finished_at=finished_at,
        )
```

---

# 12. Small utils

## `app/utils/ids.py`

```python
from __future__ import annotations

import uuid


def generate_request_id() -> str:
    return str(uuid.uuid4())
```

---

## `app/utils/time.py`

```python
from __future__ import annotations

from datetime import datetime, timezone


def utc_now() -> datetime:
    return datetime.now(timezone.utc)
```

---

## `app/utils/geo.py`

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable

from sentinelhub import BBox, CRS


@dataclass
class AoiCell:
    bbox: BBox
    region: str


def build_aoi_grid(region_codes: Iterable[str]) -> list[AoiCell]:
    """
    Build a list of AOI cells (BBox + region string) for ingestion.

    For now, this is just a stub; real implementation should:

    - Map each region to geographic bounds
    - Subdivide into a grid of smaller BBoxes
    """
    cells: list[AoiCell] = []

    # TODO: implement grid building for TH / KH
    # Example stub: single global bbox
    bbox = BBox(bbox=[100.0, 10.0, 105.0, 15.0], crs=CRS.WGS84)
    for region in region_codes:
        cells.append(AoiCell(bbox=bbox, region=region))

    return cells
```

---

# 13. Simple script for indexing tiles

## `scripts/index_satellite_tiles.py`

```python
from __future__ import annotations

import asyncio

from app.db.session import async_session_factory
from app.services.satellite_indexer_service import SatelliteIndexerService


async def main() -> None:
    async with async_session_factory() as session:
        svc = SatelliteIndexerService(db_session=session)
        stats = await svc.ingest_latest_tiles()
        print("Ingestion stats:", stats)


if __name__ == "__main__":
    asyncio.run(main())
```

---

This skeleton gives you:

* **Clean FastAPI layering** (routers → services → clients → models), aligned with recent best-practice guides.
* Qdrant + Sentinel Hub integration points wired as stubs that Cursor / your team can fill with real logic.
* Clear extension points for swapping in a modern cross-view model (TransGeo/LPN/UAV).

You can now drop this into Cursor, spin up multiple agents (frontend, geoloc, ingestion, infra) and let them flesh out implementations, tests, and concrete model code.
