# DyeingTime — AI Short-Drama Factory

English | [简体中文](README.md)

<p align="center">
  <img src="./docs/img/logo.png" alt="DyeingTime Logo" width="160" />
</p>

<p align="center">
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License: Apache 2.0" />
  </a>
</p>

DyeingTime is an all-in-one production workbench for AI-generated short dramas (vertical micro-dramas).

It covers the full pipeline in one place: script input → intelligent storyboard breakdown → character / scene / prop consistency management → shot preparation → image, video and voice generation → task tracking → final export.

## Screenshots

| Project overview | Asset management |
| --- | --- |
| ![Project overview](./docs/img/project.png) | ![Asset management](./docs/img/资产管理.png) |

## Core capabilities

- **Script understanding & storyboard breakdown** — split a chapter script into shots and extract characters, scenes, props, costumes and dialogue.
- **Shot preparation workflow** — review and confirm extracted candidates before a shot becomes ready for generation.
- **Asset consistency** — manage characters, actors, scenes, props and costumes as reusable entities linked at shot level, reducing visual drift across shots.
- **Shot-level generation** — keyframes, reference images, video prompts, and single or batch image / video / voice generation.
- **Unified task center** — asynchronous text, image, video and audio tasks with visible status, progress and cancellation.
- **Model & prompt infrastructure** — multiple providers and models (text, image, video, audio), prompt templates, and OpenAPI-driven frontend integration.

## Tech stack

- **Frontend**: React 18 + TypeScript 5 + Vite 5, Ant Design 5, Tailwind CSS 3, Zustand
- **Backend**: FastAPI + Uvicorn, SQLAlchemy 2.0 (async), Celery + Redis, LangChain / LangGraph
- **Infrastructure**: MySQL 8, Redis 7, RustFS (S3-compatible object storage)

## Quick start (Docker)

```bash
cp deploy/compose/.env.example deploy/compose/.env
docker compose --env-file deploy/compose/.env -f deploy/compose/docker-compose.yml up -d --build
```

- Frontend: `http://localhost:7788`
- Backend API: `http://localhost:8000` (Swagger UI at `/docs`)

Model provider API keys are not included in this repository. After startup, open **AI Studio → Model Management** in the frontend and fill in your own keys for the providers you use.

For detailed deployment notes and troubleshooting, see [部署说明.md](./部署说明.md) (Chinese).

## License

Copyright © 2026 Timeregainedme

This project is licensed under the Apache License, Version 2.0. You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the [LICENSE](./LICENSE) file for the specific language governing permissions and limitations under the License.
