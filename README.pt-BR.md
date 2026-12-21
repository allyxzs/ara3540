# Luz de retrato · Planejador de ensaio · ARA 3540

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planeja uma sessão de quadros de retrato: tempo total com margem, quadros por configuração e ritmo.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planeja uma sessão de quadros de retrato: tempo total com margem, quadros por configuração e ritmo. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Planeje configurações, não só quadros: trocar luz e lugar consome o relógio.
- A margem é para a foto que você não esperava; proteja-a.
- Quadros por hora dizem se o plano é calmo ou frenético.
- Termine a lista da sessão com um quadro feito só para você.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:35400> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Quadros planejados** = `150.0`
- **Configurações / cenas** = `6.0`
- **Minutos por configuração** = `12.0`
- **Margem (%)** = `15.0`

Saídas:

- **Minutos de sessão (com margem)**: `82.8`
- **Quadros por configuração**: `25.0`
- **Minutos de margem**: `10.8`
- **Quadros por hora**: `108.7`

```console
$ ./bin/ara3540 demo
Portrait Lighting Shoot Planner
{"agent": "ara3540", "name": "Portrait Lighting Shoot Planner", "inputs": [150.0, 6.0, 12.0, 15.0], "result": [82.8, 25.0, 10.8, 108.7]}
$ ./bin/ara3540 calculate 150.0 6.0 12.0 15.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3540","port":35400}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não fotômetro: a matemática de exposição é exata para o modelo (EV, stops, pares equivalentes), mas cena real, medição e gosto decidem o quadro. Armazenamento e impressão são estimativas - verifique backups e impressões de teste. Suas fotos nunca saem desta máquina.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
