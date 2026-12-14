# 🏠 PhotoSpace

PhotoSpace turns a room photo, or a typed room, into a furnished layout that stays inside a budget and a set of hard geometric rules. A sentence becomes a structured requirement. The solver returns a small Pareto set, and the page shows the floor plan, the bill of materials, a 3D view, and an explanation tied to the solver trace.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
</p>

![Floor plan](./assets/Floor_Plan.png)

## Table of Contents

- [Architecture](#architecture)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [How to Run](#how-to-run)
- [Visual Overview](#visual-overview)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)

## Architecture

The browser talks only to the Next.js app on port 3000. Next.js route handlers call FastAPI on `127.0.0.1:8001`. Postgres stores the furniture catalog, RAG chunks, scenes, and designs.

* **Next.js page:** Room form, sentence box, photo upload, Pareto chart, 2D plan, bill of materials, 3D view, explanation, what-if, and version comparison.
* **FastAPI:** Scene save, photo-to-scene, requirement parsing, optimization, explanations, counterfactuals, and the optional render.
* **Stage 1 solver:** OR-Tools CP-SAT on a 0.05 m grid. Shapely checks the placement independently.
* **Stage 2:** A weight sweep over catalog items, then a Pareto set of about 4 to 8 labelled designs.
* **RAG:** pgvector cosine distance plus Postgres full-text search, then a reranker. Retrieved numbers are shown beside the requirement. They do not replace the solver constants.
* **Ollama:** `qwen2.5:7b` parses the sentence and rephrases the explanation. `qwen2.5vl:7b` is an advisory critic on a rendered image.
* **Perception and render:** Room classification, detection, segmentation, and depth run one model at a time in `.venv-train`. Stable Diffusion 1.5 with ControlNet-depth can preview a design. A disagreement with the geometry checker is logged, and the design stays as the solver left it.

Dataset archives and model weights stay on disk. Checksums and licenses are in `docs/DATASETS.md` and `docs/LICENSES.md`. Measured runs are in [`docs/reports/`](docs/reports/).

## Features

- **Room input:** Type length, width, height, doors, windows, and objects to keep. Or upload a photo with an optional known length. The API strips EXIF and GPS, and the worker blurs faces before the rest of the pipeline.
- **Requirement:** A sentence is parsed into budget, categories, style, occupancy, accessibility, and the six weights. The structured fields stay editable. A failed parse returns HTTP 422 and leaves the form as it was.
- **Hard constraints:** No overlap, opening clearance, circulation, budget, required categories, a low-confidence inset, and accessible turning space. An infeasible room returns a readable reason and no plan.
- **Pareto set:** Cost, style fit (CLIP text similarity), space fit, and a material sustainability lookup. Catalog prices are synthetic INR.
- **Views:** 2D plan, bill of materials, and a React Three Fiber scene. A catalog item with a cleaned Objaverse mesh is drawn as that mesh. Other items stay boxes.
- **Explanation and what-if:** Each sentence is checked against the optimizer trace. A what-if warm-starts from the previous placement. Version comparison shows items added, removed, and moved, plus the cost and score change.
- **Preview image:** Depth and segmentation maps, with an inpaint mask for objects the optimizer added or moved. Pixel-locked regions stay put.

## Technologies Used

- **Frontend:** Next.js, React, Tailwind CSS, React Three Fiber
- **Backend:** FastAPI, SQLAlchemy, Alembic, PostgreSQL, pgvector
- **Geometry:** OR-Tools CP-SAT, Shapely
- **Retrieval and style:** bge-small-en-v1.5, bge-reranker-base, CLIP
- **Photo pipeline:** ConvNeXt-Tiny, YOLO-World, SAM2, Depth Anything V2
- **Language and preview:** Ollama (`qwen2.5:7b`, `qwen2.5vl:7b`), Stable Diffusion 1.5, ControlNet-depth
- **Development:** uv, Docker Compose, Ruff, pytest, Playwright

## Prerequisites

- Python 3.11.9
- [uv](https://docs.astral.sh/uv/)
- Docker, with Compose
- Node.js and npm
- [Ollama](https://ollama.com/) with `qwen2.5:7b` for sentence parsing and explanations

Photo estimates and generated images also need the weights under `models/` and the training environment described in `requirements-train.txt`. A typed room still solves without those files. The critic image path uses `qwen2.5vl:7b`.

## Installation and Setup

```bash
git clone https://github.com/Sameer-G30/ai-space-designer.git
cd ai-space-designer
cp .env.example .env
uv sync --all-groups
docker compose up -d
uv run alembic upgrade head
```

`.env.example` already contains a local Postgres URL. Replace `POSTGRES_PASSWORD` and the matching password in `DATABASE_URL` before you use anything beyond your own machine.

Pull the parser:

```bash
ollama pull qwen2.5:7b
```

## How to Run

Terminal 1, from the repository root:

```bash
uv run --env-file .env uvicorn spacedesigner.api.main:app --host 127.0.0.1 --port 8001
```

Terminal 2, the page:

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The page should show `API status: ok`. The default home office is a 6 m by 6 m room. Choose **Save room and solve**, then click another Pareto point and confirm the plan, the bill of materials, and the 3D view follow it.

### Tests

```bash
uv run pytest
uv run ruff check .
```

From `frontend/`:

```bash
npm run lint
npm run build
npm run test:e2e
```

`npm run test:e2e` expects Postgres and the API on port 8001. It starts the Next.js dev server when port 3000 is free.

## Visual Overview

### Room form
![Room form](./assets/Room_Form.png)

### Pareto set
![Pareto set](./assets/Pareto.png)

### Floor plan
![Floor plan](./assets/Floor_Plan.png)

### 3D view
![3D view](./assets/View_3D.png)

### Explanation
![Explanation](./assets/Explanation.png)

## Future Enhancements

- **Human preference scores:** The blank pairwise sheet in `docs/reports/preference/` is ready for ratings.
- **Richer furniture data:** Bring in 3D-FRONT and 3D-FUTURE for style, material, and dimension labels.
- **Richer previews:** SDXL, or a second ControlNet on the segmentation map.
- **Hosted deployment:** Serve the page and the API outside the local Docker and Next.js processes.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request.
