# MCP Server Planning — NHTSA vPIC Client

## a. Underlying API Selection

**Public API chosen:** NHTSA Vehicle API (vPIC — Vehicle Product Information Catalog)

**Base URL:** `https://vpic.nhtsa.dot.gov/api/vehicles/`

**Purpose:** vPIC is the National Highway Traffic Safety Administration's public catalog of vehicle data. It lists vehicle variables — what a vehicle can have, such as airbags, braking systems, and lighting — and it decodes Vehicle Identification Numbers (VINs) into structured vehicle details.

**Why it is suitable for exposure to an AI model:** it is free, requires no API key, is stable, and returns simple, well-structured JSON. I have already verified it live: `GetVehicleVariableList` returns 145 variables, 11 of which belong to the "Active Safety System" group. The response shape is a `Results` array of objects with `ID`, `Name`, `Description`, and `GroupName`. That shape maps cleanly onto a tool call, a table, and a form dropdown, and the model can work with it without guessing at the format.

**How this RESTful service adheres to resource identification and statelessness:** every resource has its own URI. The variable list is one resource (`/GetVehicleVariableList`), the allowed values for one variable are another (`/GetVehicleVariableValuesList/{variableName}`), and each VIN decode is its own resource (`/DecodeVin/{vin}`). The API is stateless: every request carries everything it needs, with no session or login. It uses standard HTTP methods, and representation is negotiated with `?format=json` — the default is XML, so the format parameter is how the client asks for JSON.

One honest limit: vPIC itself is read-only. It only supports GET. So the full CRUD part of this plan does not write to NHTSA. It writes to my own Flask backend, which stores saved vehicle notes and saved VIN decodes in SQLite. The MCP server talks to vPIC for public reads and to my backend for the saved records. That keeps the design honest about what each system can actually do.

### Extended RESTful API — all four CRUD operations

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/vehicles/GetVehicleVariableList?format=json` | GET | All vehicle variables: `ID`, `Name`, `Description`, `GroupName`. |
| `/api/vehicles/GetVehicleVariableValuesList/{variableName}?format=json` | GET | Allowed values for one variable. |
| `/api/vehicles/DecodeVin/{vin}?format=json` | GET | Decoded fields for a VIN, as a `Results` array of `Variable` / `Value` pairs. |
| `http://127.0.0.1:5000/vehicles/` | GET | All saved vehicle notes from my backend. |
| `http://127.0.0.1:5000/vehicles/{id}` | GET | One saved vehicle note by ID. |
| `http://127.0.0.1:5000/vehicles/` | POST | Create a saved note. Accepts JSON `{ "vin", "variable_name", "note" }`. Returns `201` with the created record. |
| `http://127.0.0.1:5000/vehicles/{id}` | PUT | Replace a saved note. Accepts JSON `{ "vin", "variable_name", "note" }`. Returns `200` with the updated record. |
| `http://127.0.0.1:5000/vehicles/{id}` | DELETE | Delete a saved note. Returns `200` with a confirmation, or `404` if the ID does not exist. |

GET is read-only and safe — it never changes anything. POST creates, PUT replaces, DELETE removes. Each endpoint addresses one resource with one verb, which is what keeps the interface predictable for the model and for a human reading the plan.

## b. MCP Capability Mapping

This server uses FastMCP. The MCP concepts it uses are the three primitives from the protocol: **tools** (functions the model can execute), **resources** (read-only data the model can read), and **prompts** (reusable templates that guide the model). Communication is JSON-RPC 2.0 over the **streamable-http** transport, running on `http://localhost:8000/mcp` by default. Streamable HTTP is the transport used in the class sticky-notes example, and it fits here because the MCP server and the REST backend both run as local HTTP services. `stdio` is a valid alternative for a single local client, but streamable HTTP is the plan because it lets the Inspector, Claude Code, LM Studio, or Codex all connect the same way.

Resource URIs are structured so the model can discover and request specific fragments: `vehicles://variables`, `vehicles://variables/active-safety`, `vehicles://notes`, and `vehicles://notes/{note_id}`. A URI names one piece of data, the same way a REST URI names one resource.

### Tools (`@mcp.tool()`)

| Tool | Parameters (input schema) | Return type | What it does |
|---|---|---|---|
| `get_vehicle_variables` | `group_name: str \| None` — optional, exact group name, e.g. `"Active Safety System"` | `str` — formatted list | GET `GetVehicleVariableList`, filters by `GroupName` only on exact equality, returns `ID`, `Name`, `Description`, `GroupName` per variable. |
| `get_variable_values` | `variable_name: str` — required, exact variable name | `str` — formatted list | GET `GetVehicleVariableValuesList/{variable_name}`, returns the allowed values for that variable. |
| `decode_vin` | `vin: str` — required, 17 characters | `str` — formatted list | GET `DecodeVin/{vin}`, returns `Variable` / `Value` pairs, skipping empty values. |
| `save_vehicle_note` | `vin: str`, `variable_name: str`, `note: str` — all required | `str` — confirmation with new ID | POST to my backend `/vehicles/`. Validates with Pydantic, stores in SQLite, returns `201`. |
| `list_vehicle_notes` | none | `str` — formatted list | GET my backend `/vehicles/`, returns all saved notes. |
| `get_vehicle_note` | `note_id: int` — required | `str` — one note | GET my backend `/vehicles/{note_id}`, returns that note or a not-found message. |
| `update_vehicle_note` | `note_id: int`, `vin: str`, `variable_name: str`, `note: str` — all required | `str` — confirmation | PUT to my backend `/vehicles/{note_id}`, returns `200` with the updated record. |
| `delete_vehicle_note` | `note_id: int` — required | `str` — confirmation | DELETE my backend `/vehicles/{note_id}`, returns a confirmation or a not-found message. |

Tool descriptions are plain, specific sentences. The model reads the description and the JSON Schema to decide when to call the tool and what arguments to pass. A vague description is a bug in this design, because the model will call the wrong tool.

### Resources (`@mcp.resource()`)

| Resource URI | Maps to | What it returns |
|---|---|---|
| `vehicles://variables` | GET `GetVehicleVariableList` | All 145 vehicle variables, read-only. |
| `vehicles://variables/active-safety` | GET `GetVehicleVariableList`, filtered to `GroupName == "Active Safety System"` | The 11 Active Safety System variables, read-only. |
| `vehicles://notes` | GET my backend `/vehicles/` | All saved vehicle notes, read-only. |
| `vehicles://notes/{note_id}` | GET my backend `/vehicles/{note_id}` | One saved vehicle note, read-only. |

Resources never change state. They are the read-only side of the server. A tool does the work; a resource just hands the model data to read. That separation is deliberate: the model can browse `vehicles://variables/active-safety` to learn what exists before it ever calls a tool.

### Prompts (`@mcp.prompt()`)

| Prompt | What it does |
|---|---|
| `vin-check` | Asks the user for a 17-character VIN, then tells the model to call `decode_vin` with that exact VIN and to report the decoded fields in plain language. |
| `active-safety-check` | Tells the model to read `vehicles://variables/active-safety`, then ask the user which variable they want values for, then call `get_variable_values` with that exact name. |
| `vehicle-note-summary` | Tells the model to read `vehicles://notes`, then summarize the saved notes: how many there are, which VINs they cover, and what each note says. |

Prompts do not call the API themselves. They structure the conversation so the model knows what input it needs, in what format, before it invokes a tool. That is the AI equivalent of a form: the prompt is the form, the tool is the submit button.

## c. Interaction Data Flow (Textual)

The three parts are the Model (the MCP Host, e.g. Claude Code or LM Studio), the MCP Client inside that host, and my MCP Server.

1. **Initialize.** The host starts the MCP client, which connects to the server at `http://localhost:8000/mcp` over streamable HTTP. The client and server exchange a JSON-RPC `initialize` message and negotiate capabilities: which tools, resources, and prompts the server offers, and which protocol version both sides support.
2. **Discover.** The client sends `tools/list`, `resources/list`, and `prompts/list`. The server returns each tool's name, description, and input schema; each resource's URI; and each prompt's template. The model now knows what it can do, without any custom code per tool.
3. **Ask.** The user asks a question in plain language, e.g. "What does this VIN decode to?" The model decides which tool fits, and what arguments it needs. If an argument is missing, the model asks the user — it does not guess.
4. **Call.** The client sends a JSON-RPC `tools/call` message with the tool name and arguments. The server validates the arguments against the tool's JSON Schema first. If they fail validation, the server returns a readable error and never touches the downstream API.
5. **Fetch.** Inside the tool function, the server makes an asynchronous HTTP call to the underlying REST API with `httpx`. Public reads go to vPIC (`https://vpic.nhtsa.dot.gov/api/vehicles/...`). Saved-note reads and writes go to my Flask backend (`http://127.0.0.1:5000/vehicles/...`). The call is `async` so one slow API response does not block the server.
6. **Map and return.** The server takes the JSON response, pulls out the fields the model needs, and formats them as a plain string. That string is the tool result, returned to the client as a JSON-RPC response. The model reads it and answers the user.

**Statelessness:** every tool execution is independent. No session, no memory between calls, no shared state on the server. Each call carries its full arguments — the VIN, the variable name, the note ID — so the server can handle the call from the arguments alone. If the same tool is called twice with the same arguments, it should return the same result (for reads) or the same kind of result (for writes, with a new ID each time for POST).

**Data validation:** validation happens twice. First, FastMCP validates the JSON-RPC input against the tool's defined schema — wrong types, missing required fields, and extra unknown fields are rejected before any downstream call. Second, the tool function validates the business rules: VIN must be 17 characters, variable name must be a real variable, note text must be non-empty. Only after both pass does the server make the REST call.

Pseudocode for a tool, following the class sticky-notes pattern:

```python
from mcp.server.fastmcp import FastMCP
import httpx

mcp = FastMCP("NHTSA Vehicle MCP")

VPIC_BASE = "https://vpic.nhtsa.dot.gov/api/vehicles"
BACKEND_BASE = "http://127.0.0.1:5000/vehicles"

@mcp.tool()
async def decode_vin(vin: str) -> str:
    """Decode a 17-character VIN into vehicle details."""
    if len(vin) != 17:
        return "I need a 17-character VIN. Please check it and send it again."
    async with httpx.AsyncClient(timeout=10.0) as client:
        response = await client.get(
            f"{VPIC_BASE}/DecodeVin/{vin}?format=json"
        )
        response.raise_for_status()
        data = response.json()
    results = [
        f"{item.get('Variable')}: {item.get('Value')}"
        for item in data.get("Results", [])
        if item.get("Value")
    ]
    if not results:
        return f"No decoded details found for VIN {vin}."
    return "\n".join(results)

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

The description is the first line of the docstring. The parameter schema comes from the function signature and type hints. The function body handles the asynchronous call, and the return is a plain string the model can read.

**Error propagation:** if the underlying REST API returns an error, the MCP server does not pass the raw HTTP error to the model. It formats it into a readable string. A vPIC `500` becomes: `"The vehicle database returned an error (500). Please try again in a moment."` A `404` on a saved note becomes: `"No saved note with ID 7 was found."` A timeout becomes: `"The vehicle database did not respond in time. Please try again."` The model gets a sentence it can act on or repeat to the user, not a stack trace.

## d. Prompt Context & Parameter Extraction

This is the form-handling equivalent for an AI interface. A normal web form has labeled fields and validation. Here, the `@prompt` definitions are the form, and the `@tool` definitions are the validation and the submit.

**How prompts elicit parameters:** each prompt names the exact inputs the model must collect before calling a tool. `vin-check` asks for one thing: a 17-character VIN. `active-safety-check` asks for one thing: a variable name, chosen from the list the model just read. A prompt for saving a note would ask for three things in order: the VIN, the variable name, and the note text. The prompt tells the model the required format for each — VIN is 17 characters, no spaces; variable name must match the list exactly; note text is a short sentence. The model asks the user for any missing piece instead of inventing it.

**Validation logic inside tools:** each tool checks its arguments before calling the downstream API.

- `vin`: must be exactly 17 characters, letters and numbers only. If it is shorter, longer, or contains a space, the tool returns: `"That VIN does not look right. A VIN is 17 characters, letters and numbers only. Please check it and send it again."`
- `variable_name`: must match a name from `GetVehicleVariableList`. If it does not match, the tool returns: `"I could not find a variable named 'X'. Here are the closest matches: ..."`, or it lists the Active Safety System variables if the user was working in that group.
- `note`: must be non-empty and under 500 characters. If it is empty, the tool returns: `"Please add a short note — one or two sentences is enough."`
- `note_id`: must be a positive integer, and the record must exist. If it does not exist, the tool returns: `"No saved note with ID 7 was found. Use list_vehicle_notes to see the saved notes."`

When the model receives one of those messages, it can correct the input and call the tool again, or ask the user for the missing piece. The error is user-friendly on purpose: it says what is wrong and what to do next, in one sentence.

**Resource safety and separation of concerns:** prompts only request information. They never change state. Tools handle all state-changing operations (POST, PUT, DELETE) and all retrieval (GET). A prompt can say "ask the user for a VIN," but only `decode_vin` or `save_vehicle_note` can act on it. That separation means a prompt template can never accidentally delete or overwrite a record, and a tool can never be triggered by a template alone — it needs a model decision and, for writes, validated arguments.

## e. Technology Stack

| Layer | Technology | Why |
|---|---|---|
| MCP server | Python 3.11+, FastMCP (`mcp[cli]`, `fastmcp`) | The MCP Python SDK. FastMCP provides the `@mcp.tool()`, `@mcp.resource()`, and `@mcp.prompt()` decorators and the streamable-http transport, matching the class sticky-notes example. |
| MCP transport | Streamable HTTP, `http://localhost:8000/mcp` | Lets the Inspector, Claude Code, LM Studio, and Codex connect the same way. `stdio` is the local alternative if only one client is used. |
| Async HTTP client | `httpx` (`httpx.AsyncClient`) | Asynchronous calls to vPIC and to my backend, so one slow response does not block the server. `requests` is the synchronous fallback used in the class example. |
| Validation | Pydantic | Validates saved-note JSON (`vin`, `variable_name`, `note`) on my backend before it reaches SQLite. FastMCP validates tool arguments against the JSON Schema first. |
| Underlying REST backend | Flask + SQLAlchemy + SQLite | My own backend for saved vehicle notes, following the Module 3 CRUD pattern. Flask serves `GET / POST / PUT / DELETE /vehicles/`, SQLAlchemy maps the table, SQLite stores the records. |
| Public API | NHTSA vPIC, `https://vpic.nhtsa.dot.gov/api/vehicles/` | Free, no key, JSON with `?format=json`. Read-only GET. |
| Testing | MCP Inspector (`npx @modelcontextprotocol/inspector`), `pytest` | Inspector tests tools, resources, and prompts over streamable HTTP. `pytest` tests the backend CRUD endpoints. |
| Environment | `uv` + virtual environment (`.venv`), Python 3.11+ | Isolated dependencies, matching the class setup. |

## f. Implementation Steps

1. **Project setup and environment configuration.** Create the folder `mcp-server-nhtsa`, create a virtual environment with `uv` or `python -m venv .venv`, activate it, and install `fastmcp`, `mcp[cli]`, `httpx`, and `pydantic`. Confirm the NHTSA vPIC endpoints still return live data with a quick `httpx` GET, and confirm my Flask backend is running on `http://127.0.0.1:5000/vehicles/`.
2. **Implement the `@tool` decorators for the primary data retrieval functions.** Build `get_vehicle_variables`, `get_variable_values`, and `decode_vin` first. Each one is a thin wrapper: validate arguments, make one async `httpx` GET to vPIC, format the `Results` array as a readable string, return it. Test each one with the Inspector before moving on.
3. **Implement the `@tool` decorators for saved-note CRUD.** Build `save_vehicle_note`, `list_vehicle_notes`, `get_vehicle_note`, `update_vehicle_note`, and `delete_vehicle_note`. Each one calls my Flask backend with the matching HTTP method (POST, GET, PUT, DELETE), validates the response, and returns a confirmation or a readable error.
4. **Define the `@resource` decorators for read-only data.** Build `vehicles://variables`, `vehicles://variables/active-safety`, `vehicles://notes`, and `vehicles://notes/{note_id}`. Each one maps to a GET on vPIC or on my backend. Resources are for browsing and context; they never write.
5. **Create the `@prompt` templates for user interaction.** Build `vin-check`, `active-safety-check`, and `vehicle-note-summary`. Each one names the inputs the model must collect and the tool it should call once it has them. Prompts ask; tools act.
6. **Integration testing using an MCP test client.** Start the server with `mcp.run(transport="streamable-http")`, open the MCP Inspector at `http://localhost:8000/mcp`, and test every tool, resource, and prompt. Test the happy path, then test the errors: a 16-character VIN, a variable name that does not exist, a note ID that does not exist, and a backend that is not running. Every error should come back as a readable sentence, not a crash.
7. **Final review and documentation of the server contract.** Re-read the tool descriptions and input schemas as the model will see them. Confirm each description says what the tool does and what it needs. Write the server contract — the list of tools, resources, prompts, and their URIs — into the README, and upload `mcp-server-planning.md` to the `mcp-server-planning` repository.
