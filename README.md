# orders-api

A small internal **Orders API** — the service AI agents connect to through the NewCore MCP Gateway in the "NIGHT SHIFT" demo.

It is intentionally tiny: the point of this repository is to give a governed AI fleet something *real* to read, triage, and (with a human's approval) write to.

## What it does

`orders-api` exposes a handful of REST endpoints over an in-memory order book:

| Method | Path | Description |
| ------ | ---- | ----------- |
| `GET`  | `/orders` | List orders (paginated) |
| `GET`  | `/orders/{id}` | Fetch a single order |
| `POST` | `/orders` | Create an order |
| `POST` | `/orders/{id}/refund` | Refund an order |

## Layout

```
src/
  app.py          # FastAPI app + routes
  models.py       # Order / LineItem models
  store.py        # in-memory order store
tests/
  test_orders.py  # endpoint tests
```

## Running

```bash
uv run uvicorn src.app:app --reload
```

## Note

This repo is a demo fixture. Nothing here is production code — it exists so the
governed agent fleet has a believable surface to operate on: reads are allowed,
writes (opening issues, merging PRs) require a human tap on the phone, and
destructive actions are blocked outright.
