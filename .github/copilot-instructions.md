## Quick context

This is a small Python MVVM-style desktop app using Tkinter/ttk for the UI.
Folder layout (important):

- `main.py` — intended app entrypoint (currently empty).
- `ui/` — Tkinter Views (e.g. `ui/car_table.py` defines `CarTable` with `COLUMNS` and Czech column labels).
- `view/` — window/container views (e.g. `view/main_windows.py`, currently empty).
- `viewmodels/` — view-models (empty now; expect binding & orchestration logic here).
- `models/` — domain models (empty now).
- `data/` — persistence / fixtures (empty now).

## Big-picture architecture notes for agents

- Pattern: MVVM (View: `ui/` + `view/`, ViewModels: `viewmodels/`, Models: `models/`, Data: `data/`).
- Expect views to be small Tkinter/ttk widgets that are wired to viewmodels by `main.py`. If adding features, keep UI logic (widgets, layout) in `ui/` and business/data logic in `viewmodels/` or `models/`.
- Example: `ui/car_table.py` exposes `CarTable` with a `COLUMNS` tuple and `COLUMNS_NAME` dict — use these constants when populating the Treeview headers and mapping model fields.

## Files & patterns to reference in changes

- `ui/car_table.py` — shows how UI widgets and localized labels are organized. Use `CarTable.COLUMNS` to iterate columns and `COLUMNS_NAME` for header text (Czech labels).
- `main.py` — intended wiring point. New features should generally be hooked up here (construct viewmodels, pass them into Views, start Tk mainloop).

## Developer workflows (assumptions & commands)

Assumptions: there is no `requirements.txt` or project metadata in the repo. This project runs as plain Python. Assume Python 3.8+ (Tkinter included on standard Windows Python builds).

Recommended local setup (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
# optional if you add dependencies
pip install -r requirements.txt
python main.py
```

If `main.py` is empty, run a small smoke script that imports and instantiates UI components for testing.

## Project-specific conventions

- UI text uses Czech labels in `ui/` files (e.g. `COLUMNS_NAME` in `ui/car_table.py`). Preserve localization when modifying headers or user-facing strings.
- Keep UI-only code inside `ui/` (widget creation, styling). Avoid placing data access or heavy logic there — put it in `viewmodels/` or `models/`.
- When adding new view widgets, follow the pattern in `CarTable`: define column constants at class-level, create a `_create_widgets()` initializer, and expose minimal public methods for data-binding (e.g. `set_items(items)` or `update_row(id, data)`).

## Integration points & external dependencies

- Currently the only runtime dependency is `tkinter` (stdlib). If you add third-party packages, include a `requirements.txt` at repo root.
- Persistence or fixtures should live in `data/` and be accessed through `models/`/`viewmodels/` layers.

## What to look for when editing

- If a change affects the UI, update `ui/` and add or update corresponding viewmodel in `viewmodels/` to preserve separation of concerns.
- Search for `COLUMNS` or `COLUMNS_NAME` when changing table schemas to update both header labels and data mappings.
- Since many files are presently empty, check `main.py` for wiring before running; the app may require adding startup code.

## Minimal examples for agents

- To populate the car table, agents should implement a viewmodel method that returns a list of dicts with keys matching `CarTable.COLUMNS`. Example shape: `{"id":1, "brand":"Škoda", "model":"Octavia", "year":2019, "price":250000, "color":"Černá", "mileage":45000}`.

## Assumptions made

- No package manifest or tests found; assumed plain Python project.
- Python 3.8+ and Windows (PowerShell) as runtime environment.

If any of these assumptions are wrong, point me to the correct files (requirements, entrypoint, or test runner) and I'll update these instructions.

---
If you want, I can also add a tiny CONTRIBUTING section or a minimal `requirements.txt` and a smoke `main.py` example to make running and testing easier — tell me which you prefer.
