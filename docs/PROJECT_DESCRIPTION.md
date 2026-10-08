# PhotoSpace: project briefing

PhotoSpace (AI Space Designer) is a local interior-design tool. A person gives it a room, either by typing the measurements or by uploading one photo, plus a sentence such as "home office, desk and chair, 80000 rupees, Scandinavian." The tool returns several legal furniture layouts, a 2D plan, a 3D view, a bill of materials, a generated picture, a written explanation, and a what-if comparison.

The furniture coordinates are not invented by a language model. A constraint solver places them. Generative models write the requirement, rephrase the explanation, comment on the picture, and paint the picture. Perception models read the photo.

The repository is [https://github.com/Sameer-G30/ai-space-designer](https://github.com/Sameer-G30/ai-space-designer). The design document is `docs/AI_Space_Designer_Blueprint.md`. Measured results are in `docs/reports/`.

The browser only talks to the Next.js page on port 3000. Next.js forwards each request to FastAPI on port 8001. The API reads `DATABASE_URL` from the process environment, so start it with `uv run --env-file .env` (or export `.env` first). A `.env` file sitting on disk is not loaded by itself.

---

## What a person can do

1. **Type a room.** Scene id, room type, length, width, height, confidence, doors and windows, and any existing objects. Existing objects can be marked "keep," which freezes them in place.
2. **Upload one room photo** (JPEG, PNG, or WebP, at most 15 MB). Optionally type one known length in metres (the longer floor side, the shorter floor side, or the ceiling height) so the estimate can be scaled. The form then fills the room fields. Every number stays editable before solving.
3. **Type a sentence** and parse it into a structured requirement: budget in INR, occupant count, style, accessibility, must-have furniture, and six objective weights. A failed parse leaves the form as it was.
4. **Edit the structured requirement by hand** after a parse, then solve.
5. **See several designs** for the same room (a Pareto set, usually a few options labeled cheapest, balanced, premium, and most sustainable). Clicking one updates the plan, the 3D view, the bill, the image, and the explanation.
6. **Read a 2D top-down plan** and a **3D view** at the solver's coordinates. A catalog item with a cleaned Objaverse file is a mesh. Every other item is a coloured box. Photo objects and kept objects stay boxes, because they are not catalog purchases.
7. **Render a picture** of the chosen design: a depth map, a segmentation map, and either a generated image or a sentence explaining why the image was not made. An advisory critic note sits under the image and does not change the design.
8. **Read the bill of materials** in synthetic INR, with catalog ids.
9. **Ask why this design** and see claims tied to the solver trace, with a check that the claims match the trace.
10. **Run a what-if** (for example a higher budget). The plan switches to the new design. The original Pareto set stays on the chart. **Compare versions** shows what was added, removed, or moved, and the change in cost and score.
11. **Get a clear "no design"** when the room cannot be solved (budget too small, door too narrow, furniture that cannot fit). That is a normal result, not an error page.

Prices in the catalog are synthetic. They are not shop prices, and the catalog has no ratings. Style tags and material scores are project labels. Sustainability is a material lookup, not a certification.

---

## How a request moves through the system

```text
Browser (localhost:3000)
  -> Next.js route handlers (/api/*)
    -> FastAPI (127.0.0.1:8001)
      -> Postgres 16 + pgvector
      -> Ollama (one language model at a time)
      -> GPU worker process (.venv-train) for the photo and the generated image
```

### 1. Room from measurements

The form in `frontend/components/request-form.tsx` checks the numbers locally, then the page posts the scene to `POST /api/scenes`, which calls FastAPI `POST /scenes`. The scene is validated with Pydantic and stored in Postgres. Nothing is generated here.

### 2. Room from a photo

`POST /api/scenes/photo` calls FastAPI `POST /scenes/photo`.

- Pillow strips EXIF and GPS and re-encodes the image.
- OpenCV **YuNet** finds faces. Those regions are blurred before any other model sees the photo.
- A child process using the CUDA environment (`.venv-train`) then runs, one model at a time, because the GPU has 8 GB:
  - **ConvNeXt-Tiny** names the room (15 types).
  - **YOLOv8s-World v2** finds furniture (26 classes).
  - **SAM 2.1 Hiera-Tiny** outlines each detection (at most 20 boxes, score at least 0.25).
  - **Depth Anything V2 Metric Indoor Small** estimates depth. Floor and walls are fitted with RANSAC (geometry, not a network).
- If the person typed one known length, the room is scaled to that length and marked high confidence. Otherwise the metric depth is used as-is and marked low confidence. Low confidence insets every wall by 10 cm when the solver runs.
- The scene is saved as the next version of that scene id. Correcting the form and solving saves another version.

Photo size without a tape measure is rough. On SUN RGB-D, metric depth alone was off by about a metre on length and width (median 96 cm and 105 cm) and 44 cm on height. That is why the form asks for a correction.

### 3. Sentence to requirement

`POST /api/requirements` calls FastAPI `POST /requirements`.

- **Qwen2.5 7B** in Ollama must return one JSON object: budget, style, occupants, must-have classes, weights, and keep-ids. Temperature is 0. The answer is capped at 400 tokens. Invalid JSON is rejected once and then returned as HTTP 422. The form is not filled on failure.
- **Hybrid search** then looks up clearance and ergonomic numbers in the standards corpus: Postgres full-text search plus **bge-small-en-v1.5** vectors in pgvector, then **bge-reranker-base** on the top 20 passages. Both embedding models run on CPU.
- Those numbers are stored beside the requirement and shown in the form. They do not replace the solver's fixed clearances (door width 0.815 m, circulation approach at openings 0.915 m, turning circle 1.525 m when accessibility is required).

On 100 gold sentences the schema was valid every time. Accuracy on fields the sentence actually stated was about 0.94. Accuracy if you also score fields the sentence never mentioned was about 0.47. Retrieval recall at 5 was about 0.97 (29 of 30 questions).

### 4. Layout

`POST /api/designs/optimize` loads the stored scene and requirement.

**Stage 1, OR-Tools CP-SAT** (`src/spacedesigner/optimizer/stage1_cpsat.py`), is the placer. It is not a neural network. It puts one catalog row per missing must-have category on a 5 cm grid. Hard rules:

- footprints do not overlap
- a door or window keeps a clear approach
- must-keep objects stay at the pose the person set
- every must-have category is present
- total catalog price stays inside the budget
- a low-confidence room is inset by 10 cm on every wall
- if accessibility is on, a turning square is reserved in the middle

The placement cost, which decides where things sit:

- beds, sofas, desks, shelves, and other large pieces go onto different walls (north, east, south, west), with the long side along the wall
- a chair is pulled to the desk, a nightstand to the bed, a coffee table to the sofa, and the same idea for the other pairs
- a dining table is pulled toward the middle of the floor
- a tiny tie-break keeps the same room from solving differently every time

Each solve uses one worker and stops after 2 seconds.

**Shapely** (`src/spacedesigner/critic/deterministic.py`) checks the finished layout again. A design that fails this check is not returned.

**Stage 2** repeats Stage 1 across a sweep of the six weights (layout, circulation, ergonomics, budget, aesthetics, sustainability) and keeps only designs that are not worse than another design on every axis. The page labels points such as cheapest, balanced, premium, and most sustainable. Style order uses cached **CLIP ViT-B/32** text vectors. CLIP itself is not loaded during a request.

On 200 synthetic rooms, 109 were solvable and 91 were honestly impossible. Among designs that came back: 0 geometry violations and 0 budget breaches. A language model asked to guess coordinates on a smaller sample violated the checker on 10 of 16 rooms. That guess is an evaluation baseline only. The product does not place furniture that way.

The six weights on the form change which catalog rows and which Pareto point are preferred. They do not replace the wall-and-companion placement cost inside Stage 1.

### 5. What the page draws

All of this uses the coordinates the solver already chose.

- **2D plan:** an SVG in the browser. North is up. Length runs west to east.
- **3D view:** React Three Fiber. Dragging orbits the camera and does not move furniture. The canvas redraws only when the view changes.
- **Meshes:** `GET /api/meshes/{itemId}` looks up `objaverse_uid` in the catalog provenance file and streams `datasets/processed/objaverse/{uid}.glb`. A row with no uid, a missing file, or a failed load stays a box for the rest of that browser session. Two "chairs" can differ because each Pareto point may buy a different catalog row. The caption shows the type (`chair`), not the catalog id. The bill's `item_id` column is the row that was bought.
- **Bill of materials:** catalog id, price, and a total in synthetic INR.

### 6. Picture, critic, explanation, what-if

`POST /designs/{id}/visualize`

- Depth and segmentation maps are rasterized from the scene graph (software rendering, not a network).
- A GPU worker runs **Stable Diffusion 1.5 inpainting** with **ControlNet-depth**. Only the mask over furniture the solver added or moved may change. Unchanged pixels are locked. Settings: fp16, 20 steps, guidance scale 7.5, ControlNet strength 0.8. The worker refuses to download weights.
- The saved detector can be run on the generated image to see whether the furniture matches the scene. On the one scored image, locked-region similarity was perfect and the detector still reported a mismatch. Treat the picture as a preview, not as proof of the layout.
- **Qwen2.5-VL 7B** writes a JSON critic note (plausible or not, short issues, and four flags: overlap, clearance, budget, missing). Temperature is 0. Disagreements with Shapely are logged. The design is not rejected or rewritten. The vision model is unloaded immediately afterward so the 7B text model can use the GPU.

`GET /designs/{id}/explanation`

- A template is filled from the trace: cost, score, binding constraints, objective terms, rejected-item count.
- Qwen2.5 7B may only rephrase those sentences (cap 700 tokens, temperature 0). Each claim is checked against the trace and stored. If Ollama is down, the template itself is stored and marked verified.
- Trace-grounded explanations matched the trace on 96 of 96 claims. The same model without the trace was right on 8 of 16.

`POST /designs/{id}/counterfactual` re-solves with hints from the previous placement. A budget change reports the score change divided by the budget change. A room-size change is saved under a new scene id.

`GET /designs/{id}/versions` reads the append-only version table. Version 1 is the snapshot. A what-if appends a diff: items added, removed, and moved, plus cost change and score change.

---

## Where generative AI is used

Only these three generate new content.

| Model | What it generates | What it does not do |
| --- | --- | --- |
| Qwen2.5 7B | The requirement JSON from a sentence, and a rephrase of the explanation | It does not choose coordinates |
| Qwen2.5-VL 7B | The critic note on the picture | It cannot move or reject furniture |
| Stable Diffusion 1.5 + ControlNet-depth | The preview image of the changed region | It does not decide the layout |

ConvNeXt, YOLO-World, SAM, Depth Anything, YuNet, CLIP, and BGE do not generate text or images. CP-SAT and Shapely are not neural networks.

Only one Ollama model is loaded at a time. The photo worker and the diffusion worker unload the chat model before they use the GPU.

---

## Models

### Trained in this project

Both were trained on an RTX 4060 Laptop (8 GB), seed `20260930`, in `.venv-train` (CUDA PyTorch). The API environment keeps a CPU build of PyTorch. Weights live in `models/` and are not in git.

**Room classifier: ConvNeXt-Tiny** (`convnext_tiny.in12k_ft_in1k`, about 28.6 million parameters).

- Why this one: a small convolutional network that fits 8 GB and is a standard image classifier. The ImageNet head was replaced with 15 room types, and the whole network was fine-tuned.
- Settings: 224 px, batch 32, 12 epochs, AdamW at learning rate 0.0002, weight decay 0.05, OneCycle schedule, label smoothing 0.1, fp16.
- Data: Places365 validation images plus SUN RGB-D frames that have a scene label, at most 300 images per room type. Train 2434, validation 358, test 331. The 24 GB Places training archive was not downloaded.
- Result: test top-1 accuracy 0.749 (248 of 331). Weakest classes included basement and home theater. Weights: `models/room_classifier.pt`.

**Detector: YOLOv8s-World v2** (`yolov8s-worldv2.pt`).

- Why this one: it can be prompted with class names, so the 26 furniture words did not require a detector designed from scratch. The small checkpoint fits 8 GB. The medium checkpoint was not trained.
- Settings this repo set: 640 px, batch 8, 30 epochs, mixed precision. Learning rate and optimizer stayed at Ultralytics defaults. Prompts use spaces (`coffee table`).
- Data: cleaned SUN RGB-D 2D boxes only. Train 7318, validation 1118, test 1098 images (6231 test boxes).
- Result: test mAP50 0.558 and mAP50-95 0.434, against a zero-shot baseline of 0.343 and 0.260. Weights: `models/detector/finetune/weights/best.pt`.

### Used as released

| Model | Role | Why it is here | How this project runs it |
| --- | --- | --- | --- |
| YuNet (`face_detection_yunet_2023mar.onnx`) | Face boxes for blurring | Small, local, runs before any other model | OpenCV, low score threshold so a miss is rarer than an extra blur |
| SAM 2.1 Hiera-Tiny (`facebook/sam2.1-hiera-tiny`) | Mask around each detection | Outlines objects without training a segmenter | At most 20 boxes, score at least 0.25 |
| Depth Anything V2 Metric Indoor Small | Metric indoor depth | Gives metres when the person does not type a length | Input 518 px. Not fine-tuned |
| CLIP ViT-B/32 text tower | Style similarity of catalog rows | Matches a style word to catalog text. Image CLIP is not used on requests | Vectors cached in `datasets/processed/phase4/clip_text.npz` (512 dimensions, 382 catalog rows) |
| bge-small-en-v1.5 | Embed the standards corpus | Small English embedder, CPU, 384 dimensions | 876 chunk vectors in `rag_chunks.embedding` |
| bge-reranker-base | Rerank the top 20 passages | Cross-encoder, more accurate than distance alone, still CPU | Loaded on first retrieval |
| Qwen2.5 7B | Parse and rephrase | Local 7B model that fits the GPU and supports a JSON schema | Ollama, temperature 0, caps 400 and 700 tokens |
| Qwen2.5-VL 7B | Advisory critic | Same size class, can read an image | Ollama, temperature 0, unloaded after the call |
| Stable Diffusion 1.5 inpainting | Preview image | SDXL does not fit 8 GB comfortably | fp16, 20 steps, guidance 7.5, local files only |
| ControlNet-depth v1.1 for SD 1.5 | Keep the preview consistent with the depth map | Conditions the paint on the rendered depth | Strength 0.8. The segmentation map is shown on the page and is not a second ControlNet |

---

## Tech stack

| Layer | Choice |
| --- | --- |
| Language and packaging | Python 3.11.9, uv, a `.venv` for the API and a `.venv-train` for GPU work |
| API | FastAPI, Pydantic, Uvicorn. Responses over 1000 bytes are gzipped |
| Data | PostgreSQL 16 with pgvector, SQLAlchemy, Alembic, Docker Compose |
| Layout | Google OR-Tools CP-SAT. Independent check with Shapely |
| Page | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Three.js, React Three Fiber |
| Language models | Ollama on `127.0.0.1:11434` |
| Vision and diffusion | PyTorch. API process is CPU. Training and the photo and diffusion workers are CUDA in `.venv-train` |
| Tests | pytest and ruff for Python. ESLint and `next build` for the page. Playwright for the full browser flow |
| Fonts on the page | Inter and Fraunces, loaded with `next/font` |

Main Python packages include FastAPI, SQLAlchemy, Alembic, psycopg, pgvector, OR-Tools, Shapely, Pillow, PyTorch, Transformers, and trimesh (mesh cleanup). The training environment adds timm, Ultralytics, and Diffusers. The page adds Three.js. Playwright drives the end-to-end test.

Database tables include scenes, requirements, designs, design versions, explanation claims, RAG chunks (with vectors), and the furniture catalog (with CLIP vectors). There is one Alembic revision. Later phases did not add columns.

---

## Datasets

Bytes stay under `datasets/` and are not committed. Licenses and checksums are in `docs/DATASETS.md`, `docs/LICENSES.md`, and `datasets/metadata/`.

| Dataset | What we kept | What it is used for |
| --- | --- | --- |
| SUN RGB-D | Images, toolbox, updated 2D boxes. The separate updated 3D-box file was not taken | Detector training and test. Room-type labels for the classifier. Photo-to-scene checks. Real-room layout error. End-to-end browser photo |
| NYU Depth V2 labeled set plus the official split file | The raw 428 GB capture was not taken | Depth error (AbsRel 0.213, RMSE 0.62 m on 654 test frames; AbsRel 0.074 after median scaling). Segmentation IoU about 0.35 on 64 frames. Some SUN images are the same NYU frames and are flagged so splits are not mixed carelessly |
| Places365-Standard 256 validation only | Train archive (about 24 GB) was not downloaded. Terms forbid redistributing the images | Indoor room photos for the classifier, split by this project. Not an official Places benchmark score |
| CubiCasa5K | Full Zenodo zip, CC BY-NC-SA 4.0 | SVG floor plans parsed into walls, doors, windows, and room polygons. 4992 of 5000 plans kept. Masks are class-id images (pixel values 0, 1, 2, 3), so they look black in a normal viewer. That is the label, not a corrupt photo. A floor-plan upload into the solver was not built |
| Objaverse | 160 furniture GLBs, each license recorded | Cleaned meshes for the 3D view. Only catalog rows with an `objaverse_uid` and a file on disk become meshes |
| Structured3D | Structure annotations and 3D boxes. Perspective image parts were not fully taken | Layout geometry checks where annotations exist. Not used to train a model |
| Standards corpus | 2010 ADA Standards, MoHUA Harmonised Guidelines 2021, plus short cited summaries | Chunked into 876 passages for retrieval. This is what BGE searches |
| Synthetic rooms | Generated in this repo from the catalog and the room taxonomy | Optimizer tests, parser gold sentences, ablation. Not photographs |
| Layout priors | Mined from SUN RGB-D, Structured3D, and CubiCasa5K | Statistics with sample counts. The solver's wall and companion rules are hand-written categories, not a direct read of these prior files |
| Furniture catalog | Built in this repo, about 382 rows | What the solver is allowed to buy. Prices, style tags, and materials are project labels |

Not taken, and not used: Places365 training images, 3D-FRONT, 3D-FUTURE, FurniScene, NYU raw video, and most of Objaverse.

The files in `floorplan/` are a CubiCasa image index (Kaggle paths, house id, drawing style, train/val/test) and a segmentation training log (loss and pixel accuracy). They do not contain room dimensions or furniture groups. The solver cannot place furniture from those CSVs.

---

## Outputs

For one solved room the person can leave with:

- a stored scene graph (room size, openings, objects, confidence, version)
- a stored requirement
- one or more designs, each with coordinates, rotation, score, cost, weights, and a trace (binding constraints and rejected catalog rows)
- a 2D plan and a 3D view
- a bill of materials
- depth and segmentation maps, and sometimes a generated PNG
- a critic note
- an explanation whose claims were checked against the trace
- a version history after a what-if

Reports already written from the evaluation runs:

- `docs/reports/optimizer_stage1.md` and `optimizer_stage2.md`
- `docs/reports/requirements_rag.md`
- `docs/reports/cv_training.md`
- `docs/reports/photo_to_scene.md`
- `docs/reports/explanations.md`
- `docs/reports/visualization_critic.md`
- `docs/reports/frontend_v2.md`
- `docs/reports/evaluation_ablation.md`
- `docs/reports/optimization_refresh.md`

---

## What was measured, in one place

- Layouts that are returned obey the hard rules (0 checker violations and 0 budget breaches on the 200-room gate). Many rooms are infeasible on purpose, and the API says why.
- The parser is reliable on words the person actually typed, and weaker on fields the sentence never mentioned.
- The room classifier is usable (about 75% top-1). The detector is better than its zero-shot start (mAP50 about 0.56) and is not a production detector.
- Photo dimensions without a known length are often off by tens of centimetres to about a metre. The UI is built around correcting them.
- Explanations stay faithful when they are tied to the trace.
- The generated image can still add furniture the solver did not place. The critic only comments.
- Human preference scores were not collected. A blank pairwise sheet is in `docs/reports/preference/`.

---

## What this project does not do

- It does not place furniture by asking a language model for coordinates.
- It does not let the vision critic accept or reject a design.
- It does not apply retrieved clearance numbers inside CP-SAT. Those numbers are recorded beside the requirement.
- It does not parse a CubiCasa floor plan or a video into the solver. COLMAP, GraphRAG, and a second ControlNet were not built.
- It does not use SDXL, NeRF, Gaussian splatting, SLAM, or reinforcement learning.
- It does not call a commercial room-design API.
- Catalog prices are not retailer prices.
- Geometry error was measured on public NYU and SUN RGB-D data, not on a tape-measured set of personal photos.

---

## How to run it

From the repository root, with Docker, Python 3.11.9, uv, and Node.js:

```bash
cp .env.example .env
uv sync --all-groups
docker compose up -d
uv run alembic upgrade head
uv run --env-file .env uvicorn spacedesigner.api.main:app --host 127.0.0.1 --port 8001
```

In `frontend/`:

```bash
cp .env.example .env.local
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Ollama must already be serving `qwen2.5:7b` for parsing and explanations, and `qwen2.5vl:7b` for the critic. Photo estimates and generated images also need the weights in `models/` and `.venv-train`. If those weights are missing, the page still solves a typed room and shows a sentence instead of a picture.

Checks:

```bash
uv run pytest
uv run ruff check .
```

From `frontend/`: `npm run lint`, `npm run build`, and `npm run test:e2e`. The browser test needs Postgres, the API on port 8001, and Ollama. It walks a SUN RGB-D photo, a parsed sentence, the Pareto set, the plan, the 3D view, the render, the bill, the explanation, one what-if, and the version table, on a desktop width and a phone width.
