# Building your own modules

A custom module is a single Python file that adds a feature to Alvie: its own API endpoints, its own data and its own MCP tools, with an on/off switch in Settings. This guide builds a complete one, **Bookshelf**, which is included at `examples/custom-modules/bookshelf.py` (in the download) and covered by Alvie's test suite (`services/api/tests/test_custom_module_example.py`).

Before you start, read [Modules](modules.md) for what a custom module can and cannot do, and [Licence and reselling](../licence-and-support.md#your-own-modules) for what you may do with modules you write.

## 1. Turn custom modules on

In `.env`:

```bash
ALLOW_CUSTOM_MODULES=true
```

Put module files in `data/custom_modules/` and restart:

```bash
docker compose up -d --force-recreate api
```

Alvie loads every `.py` file in that folder whose name does not start with `_`, in alphabetical order, and calls its `register_module(registry)` function once at start-up. Changes to a module take effect on the next restart.

## 2. The smallest possible module

```python
from app.core.modules import ModuleRegistry, ModuleSpec


def register_module(registry: ModuleRegistry) -> None:
    registry.register(
        ModuleSpec(
            id="hello",
            title="Hello",
            description="My first module.",
            category="addon",
            icon="puzzle",
        )
    )
```

Restart, open `Settings -> Advanced -> Features and add-ons`, and **Hello** is listed with an on/off switch. If the file has an error, the rest of Alvie starts normally and the error appears in the same place.

## 3. `ModuleSpec` reference

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Unique, lowercase, letters, digits and `_`. Used in URLs, settings and table names. Never change it after release |
| `title` | yes | Name shown in Settings |
| `description` | yes | One sentence shown in Settings |
| `category` | yes | `core`, `daily`, `knowledge`, `integrations` or `addon`. Use `addon` for your own modules |
| `icon` | yes | A [Lucide](https://lucide.dev/icons) icon name such as `book-open`, `puzzle`, `tag` |
| `route` | no | Leave empty: custom modules cannot add pages to the web app |
| `enabled_by_default` | no | `True` (default) or `False` |
| `can_disable` | no | Keep `True` for custom modules |
| `router` | no | A FastAPI `APIRouter`, mounted under `/api` |
| `mcp_registrar` | no | A function that adds MCP tools (see step 6) |

## 4. Add API endpoints

Create a FastAPI router. Alvie mounts it under `/api`, so a prefix of `/ext/bookshelf` becomes `/api/ext/bookshelf`.

```python
from fastapi import APIRouter, Depends, Request
from app.core.modules import require_module_enabled

router = APIRouter(
    prefix="/ext/bookshelf",
    tags=["bookshelf"],
    dependencies=[Depends(require_module_enabled("bookshelf"))],
)


@router.get("")
async def list_books(request: Request) -> dict:
    db = request.app.state.db
    return {"books": await db.fetch_all("SELECT * FROM ext_bookshelf_books")}
```

Then pass it to the spec: `ModuleSpec(..., router=router)`.

Points to know:

- **Sign-in is automatic.** Every `/api` route requires the internal token and a signed-in user, so your endpoints are private without extra code.
- **Use the `/ext/<your id>` prefix** so your routes can never clash with Alvie's own, now or in future versions.
- **From the browser or a script**, call your endpoints through the web container: `https://<your host>/api/proxy/ext/bookshelf`. Requests that change data must come from the same origin (the browser does this for you), or use a signed-in session from a script.
- **Validate input** with Pydantic models, as in the example. Request bodies are limited to 2 MB.

### Respect the on/off switch

Routers are mounted once at start-up, so switching a module off in Settings does not remove its routes by itself. Add the `require_module_enabled("<your id>")` dependency to the router (as above): while the module is off, every endpoint answers `404` with "The bookshelf module is switched off."

## 5. Store data

Use Alvie's database through `request.app.state.db` (or `ctx.db` in MCP tools). It is SQLite in WAL mode with serialised writes.

| Method | Use |
|---|---|
| `await db.fetch_all(sql, params)` | List of rows as dictionaries |
| `await db.fetch_one(sql, params)` | One row as a dictionary, or `None` |
| `await db.execute_write(sql, params)` | One write. Returns the last inserted row id, not the number of rows changed |
| `async with db.write_connection() as conn:` | Several writes in one transaction (`await conn.execute(...)`) |

Rules that keep your module safe through Alvie upgrades:

- **Name your tables `ext_<module id>_<name>`** (for example `ext_bookshelf_books`). Alvie's own tables never use the `ext_` prefix.
- **Create tables with `CREATE TABLE IF NOT EXISTS`** on first use, as the example's `ensure_table` does. To change a table later, add columns with `ALTER TABLE ... ADD COLUMN` guarded by a check of `PRAGMA table_info`, and keep a schema version for your module in a row of your own table.
- **Never write to Alvie's own tables.** Read them if you need to, but their structure may change between versions. Use Alvie's API instead where one exists.
- **Always use `?` parameters**, never string formatting, for values.
- Your tables are included in Alvie's automatic backups because they live in the same database.

### Files and settings

- Write files only under `request.app.state.settings.data_dir / "ext" / "<module id>"`.
- For a secret such as an API key, read it from an environment variable or a file in that folder. The key fields in Settings only accept Alvie's own keys.

## 6. Add MCP tools

MCP tools let Claude Desktop, Cursor and other MCP clients use your module through Alvie's `/mcp` endpoint ([Extensions](extensions.md#use-alvie-from-other-ai-apps)).

```python
from app.core.modules import ModuleContext


def register_tools(mcp, ctx: ModuleContext) -> None:
    @mcp.tool()
    async def bookshelf_list(status: str = "reading") -> list[dict]:
        """List books on the user's bookshelf with the given status (want, reading or finished)."""
        if not await ctx.is_enabled("bookshelf"):
            return []
        return await ctx.db.fetch_all(
            "SELECT title, author FROM ext_bookshelf_books WHERE status = ?", (status,)
        )
```

Then pass it to the spec: `ModuleSpec(..., mcp_registrar=register_tools)`.

- A registrar that takes two arguments receives a `ModuleContext` with `settings`, `db`, `registry`, `knowledge_index` (search your notes with `await ctx.knowledge_index.search("query")`) and `is_enabled(module_id)`. A registrar with one argument (`register_tools(mcp)`) also works.
- **Prefix tool names with your module id** (`bookshelf_list`), so they cannot clash with Alvie's tools or another module's.
- **Write a clear docstring.** It is the description the AI client reads to decide when to use the tool.
- Check `ctx.is_enabled(...)` so the tool does nothing while your module is switched off.
- Tools are available to MCP clients with your access token. They are not added to Alvie's own chat.

## 7. The complete example

`examples/custom-modules/bookshelf.py` (in the download) puts it together: a router with list, add and delete endpoints that obey the switch, its own table, input validation, and an MCP tool with database access. Copy it into `data/custom_modules/`, restart, then try it:

```bash
curl -s https://<your host>/api/proxy/ext/bookshelf \
  -H "Cookie: alvie_session=<your session cookie>"
```

Or ask Claude Desktop connected to Alvie: "What am I reading at the moment?"

## 8. Test your module

Alvie's test suite shows the pattern in `services/api/tests/test_custom_module_example.py`: copy the module into a temporary data folder, create the app with `allow_custom_modules=True`, complete setup with the test client, then call your endpoints and tools. Run it with:

```bash
cd services/api && uv run pytest tests/test_custom_module_example.py
```

## 9. A calendar filter, the simplest hook

To change calendar events without a whole module, add `data/custom_modules/calendar_filters.py` with a `filter_event` function (this also needs `ALLOW_CUSTOM_MODULES=true`). It runs after your visual filter rules, on events shown by the calendar API. It receives each event as a dictionary and returns it (changed or not), or `None` to hide it:

```python
def filter_event(event: dict) -> dict | None:
    if event["title"].startswith("[private]"):
        return None
    event["title"] = event["title"].replace("Zoom: ", "")
    return event
```

## Security and good manners

- **A module runs inside Alvie with full access**: the database, every stored key and the network. Write it as carefully as Alvie itself, and tell your users the same is true of modules they install from you.
- **Make outbound requests through Alvie's safe client** so a URL from a user or a web page cannot reach internal addresses:

  ```python
  from app.core.ssrf import create_safe_async_client, read_bounded_bytes, validate_outbound_url

  url = validate_outbound_url(user_url)
  async with create_safe_async_client(timeout=15.0) as client:
      status, headers, body = await read_bounded_bytes(client, "GET", url, max_bytes=1_000_000)
  ```

- **Treat text from outside as data**, not instructions, if you pass it to an AI model.
- **Keep work short.** Endpoints share the API's event loop; run anything slow with `await asyncio.to_thread(...)`, and anything that might never finish on hostile input with `app.core.bounded.run_bounded`.
- **Never log secrets or personal data.**
- **Do not import from Alvie's internals beyond what this guide shows.** The supported interface for modules is `app.core.modules` (`ModuleSpec`, `ModuleRegistry`, `ModuleContext`, `require_module_enabled`), the database methods above, `app.core.ssrf` and `app.core.bounded`. Anything else may change in any release.

## Compatibility

The aim is to keep the module interface above compatible throughout v1.x, so modules written for v1.0 keep loading. If a release has to change it, its release notes will say what changed and what to use instead.

## Sharing or selling your module

Modules you write are yours. You can publish them, share them or sell them, as long as they do not include Alvie's own code; your users need their own Alvie licence. See [Licence and reselling](../licence-and-support.md#your-own-modules).
