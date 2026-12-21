# Portrait Lighting Shoot Planner · ARA 3540

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans a portrait frames session: total time with buffer, frames per setup and shooting pace.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans a portrait frames session: total time with buffer, frames per setup and shooting pace. The demo is offline and deterministic: same input, same output, every time.

- Plan setups, not just frames: changing light and place eats the clock.
- The buffer is for the shot you did not expect; protect it.
- Frames per hour tells you if the plan is calm or frantic.
- End the session list with one frame made only for you.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:35400> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Frames planned** = `150.0`
- **Setups / scenes** = `6.0`
- **Minutes per setup** = `12.0`
- **Buffer (%)** = `15.0`

Outputs:

- **Session minutes (with buffer)**: `82.8`
- **Frames per setup**: `25.0`
- **Buffer minutes**: `10.8`
- **Frames per hour**: `108.7`

```console
$ ./bin/ara3540 demo
Portrait Lighting Shoot Planner
{"agent": "ara3540", "name": "Portrait Lighting Shoot Planner", "inputs": [150.0, 6.0, 12.0, 15.0], "result": [82.8, 25.0, 10.8, 108.7]}
$ ./bin/ara3540 calculate 150.0 6.0 12.0 15.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3540","port":35400}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not a light meter: exposure math is exact for the model (EV, stops, equivalent pairs), but real scenes, metering and taste decide the frame. Storage and print figures are estimates - verify backups and test prints. Your photos never leave this machine.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
