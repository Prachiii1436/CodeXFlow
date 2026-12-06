# CodeXFlow

CodeXFlow is a beginner-friendly flowchart editor that validates visual program logic and generates readable C++ source code. The frontend is plain HTML, CSS, and JavaScript with SVG nodes and connectors. The API uses Python, FastAPI, Pydantic, and Uvicorn.

The first version has no login and does not need MySQL. The editor saves the current flowchart in the browser's local storage. The optional SQL schema is included as a starting point for future project persistence; the API does not currently expose database save or load routes.

## Project layout

```text
CodeXFlow/
├── frontend/
│   ├── index.html              # Landing page
│   ├── editor.html             # Interactive flowchart editor
│   ├── code.html               # Generated C++ view
│   ├── flowchart.html          # Redirect for older links
│   ├── css/style.css
│   └── js/
│       ├── api.js               # Fetch API client
│       ├── editor.js            # SVG editor and local save
│       └── code.js              # C++ generation, copy and download
├── backend/
│   ├── main.py                  # FastAPI app and routes
│   ├── schemas.py               # Pydantic request and response models
│   ├── validator.py             # Graph and expression validation
│   ├── generator.py             # Structured C++ generator
│   ├── database.py              # Optional MySQL connection helper
│   ├── models.py                # Optional persistence models
│   ├── requirements.txt
│   └── .env.example
├── database/schema.sql          # Optional project table schema
└── README.md
```

## Run on Windows

### 1. Start the backend

Open PowerShell in `C:\xampp\htdocs\CodeXFlow\backend`:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The API is at `http://127.0.0.1:8000`. Interactive API docs are at `http://127.0.0.1:8000/docs`. MySQL and XAMPP are not needed to start the API.

### 2. Open the frontend

Use VS Code Live Server on `frontend/index.html`, or serve the `frontend` folder with any static HTTP server. For example, from the project root:

```powershell
python -m http.server 5500 --directory frontend
```

Then open `http://127.0.0.1:5500`. The frontend sends validation and generation requests to `http://127.0.0.1:8000`.

## Use the editor

1. Select blocks in the left palette. Only one Start and one End block are allowed.
2. Drag blocks to arrange them. Select a block to edit its properties on the right.
3. Click **Connect**, select the source block, then select its destination. Decisions ask whether the edge is True or False. Loops ask whether it enters the body or exits.
4. To close a loop, connect the last body block back to the Loop block. This creates a connection with `branch: "back"`.
5. Click **Save** to store the flowchart in this browser. Click **Validate** to check it, or **Generate C++** to validate and generate the program.
6. In the code page, copy the source or download `generated_code.cpp`.

Three sample flowcharts are available in the editor: Number doubler, Check positive, and Count to five.

## Shared flowchart JSON format

The frontend and backend use the same JSON structure. Coordinates are canvas positions in pixels. Branch names are lowercase.

```json
{
  "nodes": [
    { "id": "start", "type": "START", "data": {}, "position": { "x": 400, "y": 80 } },
    { "id": "read-a", "type": "INPUT", "data": { "variable": "a", "datatype": "int", "prompt": "Enter a number: " }, "position": { "x": 400, "y": 210 } },
    { "id": "square", "type": "PROCESS", "data": { "expression": "square = a * a" }, "position": { "x": 400, "y": 340 } },
    { "id": "show", "type": "OUTPUT", "data": { "expression": "square" }, "position": { "x": 400, "y": 470 } },
    { "id": "end", "type": "END", "data": {}, "position": { "x": 400, "y": 600 } }
  ],
  "connections": [
    { "from": "start", "to": "read-a", "branch": null },
    { "from": "read-a", "to": "square", "branch": null },
    { "from": "square", "to": "show", "branch": null },
    { "from": "show", "to": "end", "branch": null }
  ]
}
```

Decision nodes need exactly one `true` and one `false` outgoing edge. Both paths must reconverge at a shared node; that node becomes the continuation after the generated `if/else`.

Loop nodes have exactly one `body` edge and one `exit` edge. The body must end with one edge whose target is the loop node and whose branch is `back`. For a `while` loop, `data` contains `{ "mode": "while", "condition": "i < 5" }`. A `for` loop uses `{ "mode": "for", "initialization": "i = 0", "condition": "i < 5", "update": "i++" }`. The loop-back edge is control flow only; the generator writes the body inside the loop and does not emit a goto.

## API examples

### Validate

`POST http://127.0.0.1:8000/validate`

```json
{
  "flowchart": {
    "nodes": [
      { "id": "s", "type": "START", "data": {}, "position": { "x": 80, "y": 40 } },
      { "id": "e", "type": "END", "data": {}, "position": { "x": 80, "y": 180 } }
    ],
    "connections": [{ "from": "s", "to": "e", "branch": null }]
  }
}
```

Successful response:

```json
{ "valid": true, "errors": [], "message": "Flowchart is valid." }
```

### Generate C++

`POST http://127.0.0.1:8000/generate`

```json
{
  "language": "cpp",
  "flowchart": {
    "nodes": [
      { "id": "s", "type": "START", "data": {}, "position": { "x": 80, "y": 40 } },
      { "id": "e", "type": "END", "data": {}, "position": { "x": 80, "y": 180 } }
    ],
    "connections": [{ "from": "s", "to": "e", "branch": null }]
  }
}
```

Successful response includes `success: true`, `language: "cpp"`, and the generated source in `code`. Invalid flowcharts return `success: false` and readable validation errors. C++ is the only supported output language.

## Test and compile

From `backend` with the virtual environment active:

```powershell
python -m unittest -v
```

Check the running API manually at `/health`, then use `/docs` to send the validate and generate examples. If `g++` is installed, save generated code as `generated_code.cpp` and compile it:

```powershell
g++ generated_code.cpp -o generated_code.exe
```

The test suite covers the API routes, sequential statements, nested decisions, `while` loops, `for` loops, nested loops, and invalid graphs. When `g++` is available, it runs C++ syntax checks for representative generated programs. The generator validates the graph shape and a safe expression subset before emitting C++, and rejects constant-true loops or loops that never update a variable used by their condition. Free-form C++ statements, arbitrary function bodies, unstructured jumps, and multiple program exits are intentionally rejected.

## Optional MySQL schema

`database/schema.sql` creates the `codexflow.projects` table for a future project-saving feature. This version saves locally in the browser and does not connect to MySQL, so no XAMPP setup or credentials are required.
