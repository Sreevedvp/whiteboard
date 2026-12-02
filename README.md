# Whiteboard

**A hand-drawn style whiteboard where shapes nest inside each other automatically, built twice: as an Angular 22 web app with a FastAPI backend, and as a native Rust desktop app on Zed's GPUI.**

![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![Signals](https://img.shields.io/badge/Zoneless-Signals-DD0031)
![Rough.js](https://img.shields.io/badge/Canvas-Rough.js-555)
![FastAPI](https://img.shields.io/badge/FastAPI-WebSockets-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-GPUI-000000?logo=rust&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-rusqlite-003B57?logo=sqlite&logoColor=white)

<!-- TODO: add a screenshot or short GIF of the web app at docs/screenshot.png -->
![Whiteboard screenshot](docs/screenshot.png)

---

## Tech stack

| Layer | Web | Desktop |
| --- | --- | --- |
| UI | Angular 22, standalone components, zoneless change detection, Signals | Rust, [GPUI](https://www.gpui.rs/) (the UI framework behind the Zed editor) |
| Rendering | HTML5 Canvas with [Rough.js](https://roughjs.com/) for the hand-drawn look | GPU rendering through GPUI |
| Backend | FastAPI, async SQLAlchemy 2.0, Pydantic v2, WebSockets | None, runs fully offline |
| Storage | PostgreSQL 16 (falls back to SQLite automatically) | SQLite via `rusqlite`, same single-table schema |
| Tests | Vitest (frontend), pytest (hierarchy rules) | `cargo test` (hierarchy, layering, storage) |

## Features

- **Shapes and text:** rectangles, diamonds and polygons, ellipses, arrows and multiline text, drawn in a sketchy Rough.js style.
- **Automatic nesting:** draw a small shape inside a bigger one and it becomes its child. Move the parent and its children move with it.
- **Dynamic inversion:** resize a child until it encloses its parent and the two swap roles.
- **Manager hierarchy:** the outermost shape in each group owns a deterministic `managerclasshash` that every nested shape carries, so a whole group can be queried and synced as one.
- **Hierarchy tree sidebar:** a collapsible tree that shows how every shape on the board is nested.
- **Layering that respects nesting:** bring forward or send back with `]` and `[` (add Ctrl, Cmd or Shift to go all the way), and containers always stay behind their children.
- **Clip to container:** turn on clipping so child shapes are cut off at their container's edge.
- **Properties panel:** edit stroke and fill colour, stroke width and style, and font size, or reset a shape to its defaults.
- **Infinite canvas:** pan with the hand tool or by holding Space, and zoom with the mouse wheel or the toolbar.
- **Live collaboration:** a per-board WebSocket channel broadcasts changes to everyone else viewing the same board.
- **Saving:** autosave with a save-status indicator, backed by a REST bulk-sync endpoint on the web and local SQLite on desktop.

## Architecture

```mermaid
flowchart LR
    subgraph Web["Angular 22 (zoneless + Signals)"]
        UI["Toolbar, properties panel, tree sidebar"] --> Canvas["Canvas + Rough.js renderer"]
        Canvas --> Model["OOP element model + ManagerClass"]
        Model --> Sync["Sync service (REST + WebSocket)"]
    end
    subgraph API["FastAPI"]
        REST["REST: /boards/{id}/elements"]
        WS["WebSocket: /boards/{id}/live"]
    end
    Sync <--> REST
    Sync <--> WS
    REST --> DB[("PostgreSQL: canvas_elements")]

    subgraph Desktop["Rust + GPUI desktop app"]
        View["WhiteboardView"] --> State["CanvasState"] --> SQLite[("SQLite: same schema")]
    end
```

Every shape is a class instance (`RectangleElement`, `EllipseElement`, `PolygonElement`, `ArrowElement`, `TextElement`) built on a shared `CommonObjectClass`, and the whole board lives in one `canvas_elements` table with `parentclass` and `managerclasshash` pointers. The desktop app models the same ideas the Rust way, with a tagged `ShapeKind` enum in a contiguous `Vec` and typed `ElementId`s instead of pointers.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the class diagram, containment rules and database schema, and [desktop/README.md](desktop/README.md) for the Rust design notes.

## Project structure

```
whiteboard/
├── frontend/   Angular 22 web app
├── backend/    FastAPI REST + WebSocket API
├── desktop/    Rust + GPUI native desktop app
└── docker-compose.yml   PostgreSQL 16 for local development
```

## Getting started

### Web app

**1. Start PostgreSQL** (optional: the backend falls back to a local SQLite file if Postgres isn't reachable)

```bash
docker compose up -d
```

**2. Start the backend**

```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python run.py
```

The API runs at `http://localhost:8000`, with interactive docs at `http://localhost:8000/docs`.

**3. Start the frontend**

```bash
cd frontend
npm install
npm start
```

Open `http://localhost:4200`.

### Desktop app

Needs a recent Rust toolchain. Developed on macOS.

```bash
cd desktop
cargo run --release
```

Boards are saved to a local `whiteboard_desktop.db` file.

## Tests

```bash
# Backend hierarchy rules (hash determinism, containment, cycle detection)
PYTHONPATH=backend pytest backend/test_hierarchy.py

# Desktop hierarchy, layering and SQLite round-trip
cd desktop && cargo test

# Frontend
cd frontend && npm test
```

## API

| Method | Path | What it does |
| --- | --- | --- |
| `GET` | `/api/v1/boards/{board_id}/elements` | Load every element on a board |
| `POST` | `/api/v1/boards/{board_id}/elements/bulk-sync` | Upsert elements and their hierarchy in one call |
| `WS` | `/api/v1/boards/{board_id}/live` | Broadcast live changes to other viewers of the board |
| `GET` | `/health` | Health check |

## Inspiration

Inspired by [Excalidraw](https://excalidraw.com).

## Author

**Sreeved V P**, frontend engineer (Angular, React, Rust). [GitHub](https://github.com/Sreevedvp)
