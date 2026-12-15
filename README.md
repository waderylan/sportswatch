# SportsWatch

A sports research agent that brings game state, prediction-market contracts, and game news into one sourced answer.

SportsWatch answers MLB, NFL, and NCAA Division I football questions through four custom MCP servers. It checks that scores, contracts, and articles refer to the same game before combining their evidence. Follow-up questions reuse the game's context within a session.

## What it does

- Retrieves scores, box scores, player statistics, and bounded play history.
- Finds Kalshi and Polymarket contracts and compares their outcome and settlement rules.
- Adds game-specific reporting through Tavily after resolving the exact game.
- Preserves source observation times and identifies missing or conflicting evidence.
- Recovers individual MCP connections after transport failures without discarding the other sources.

## Example

Ask for a game brief with a box score, market prices, and roster news, then ask a follow-up about the same game. The response separates sporting results from contract settlement and keeps each provider's timestamp.

In a [recorded deployed request](COURSEWORK.md#live-example), nine successful MCP calls combined a postseason game summary, box score, two market contracts, and news. The contract matcher identified different rescheduling and cancellation rules, so the answer did not present the two prices as interchangeable.

## Architecture

```mermaid
flowchart LR
    User[User] --> API[FastAPI]
    API --> Agent[LangGraph agent]
    Agent <--> Model[Configured language model]
    Agent <--> Memory[Session checkpointer]
    Agent <--> MCP[MCP client and connection pool]
    MCP <--> Sports[Sports-state server]
    MCP <--> Kalshi[Kalshi server]
    MCP <--> Poly[Polymarket server]
    MCP <--> News[Tavily server]
    MCP --> Checks[Typed evidence and contract checks]
    Checks --> Agent
```

**Stack:** Python 3.12, FastAPI, LangGraph, FastMCP, Docker, Google Cloud Run.

The model chooses tools discovered through MCP `tools/list` and invokes them through `tools/call`. The host validates the returned evidence and computes contract comparisons before final synthesis. Independent requests can run concurrently; detail requests use identifiers returned by discovery.

The deterministic contract matcher returns `equivalent`, `different`, or `ambiguous`. The model cannot promote an ambiguous comparison to equivalent. Matching covers supported full-game winner contracts; other contract types require different checks.

## Run locally

Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```powershell
git clone https://github.com/waderylan/sportswatch.git
cd sportswatch
uv sync --all-extras
Copy-Item .env.example .env
```

Set `GEMINI_API_KEY` in the ignored `.env`, then start the API:

```powershell
uv run python main.py
```

The configured Gemini key takes precedence over the optional OpenAI-compatible backend. `TAVILY_API_KEY` is optional for rate-limited keyless search. Provider settings are in [.env.example](.env.example).

```powershell
$body = @{ query = "Find the latest Yankees game and summarize its box score."; session_id = "demo-1" } | ConvertTo-Json
Invoke-RestMethod http://127.0.0.1:8080/chat -Method Post -ContentType application/json -Body $body
```

Reuse `session_id` for follow-ups. `/chat/inspect` adds bounded tool activity; `/health` reports service health. Memory lasts for the running instance and is lost when that instance stops. Session IDs are not authentication.

## Verification and boundaries

```powershell
uv run pytest -m "not live_smoke"
uv run ruff check .
uv run ruff format --check .
uv run mypy src
```

The default suite uses recorded fixtures and scripted model decisions rather than paid model calls. The [adversarial test report](docs/research/ADVERSARIAL_TESTING_REPORT.md) documents transport closure, invalid responses, tool errors, and provider failures. Opt-in provider and model checks are in [tests/live](tests/live/).

ESPN's public JSON is undocumented. MLB StatsAPI supplies an MLB-only fallback; NFL and college football have no fallback. This is a read-only research service: it does not trade, access betting accounts, or generate betting picks. No public hosted demo is advertised here.

## Documentation

- [Contract matching](docs/research/CONTRACT_MATCHING.md)
- [Sports-state design](docs/research/GAME_STATE_MCP.md)
- [Web research boundaries](docs/research/WEB_RESEARCH_MCP.md)
- [Deployment, recorded costs, and original course README](COURSEWORK.md)
- [Assignment requirements](docs/assignment/Assignment_1_Description.md)

Built by Rylan Wade for USC CSCI 599. Data integrations use [Kalshi](https://docs.kalshi.com/), [Polymarket](https://docs.polymarket.com/market-data/overview), [MLB StatsAPI](https://docs.statsapi.mlb.com/), ESPN public JSON, and [Tavily](https://docs.tavily.com/).
