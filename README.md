# Squares & Parks Chronicler · ARA 6018

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6018/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6018/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Squares & Parks Chronicler logo">

**Diary of visits to city parks.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Diary of visits to city parks. The demo is offline and deterministic: same input, same output, every time.

- Write the city diary while it is warm: the new corner shop, the changed bus line and the fix you will thank yourself for next month.
- Parks are the city's living room: trees, birds, shade and a bench with your name on it, mapped by visiting.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline. For health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60180> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **City events to record (park visits)** = `70.0`
- **Already recorded** = `17.5`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `9.0`

Outputs:

- **Still to record**: `52.5`
- **Needed per week**: `5.83`
- **Projected recorded**: `44.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara6018 demo
Squares & Parks Chronicler
{"agent": "ara6018", "name": "Squares & Parks Chronicler", "inputs": [70.0, 17.5, 3.0, 9.0], "result": [52.5, 5.83, 44.5, 25.0]}
$ ./bin/ara6018 calculate 70.0 17.5 3.0 9.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6018","port":60180}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. Parks are the city's living room: trees, birds, shade and a bench with your name on it, mapped by visiting.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
