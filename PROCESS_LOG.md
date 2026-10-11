# SportsWatch MCP Process Log

Rylan Wade, CSCI 599 Assignment 1

## AI tools used

- OpenAI Codex with GPT-5.6 Sol on my education subscription and GPT-6 Sol on my personal subscription for planning, implementation, debugging, and documentation.
- TypeSafe Jev through the Vercel AI Gateway for a contract-matching experiment; I did not record the model version and removed it from the final agent.
- Gemini 3.8 Flash as the deployed agent model on Cloud Run.
- Claude Code with Sonnet 5.5 to reproduce and fix a Tavily research bug.

## Development narrative

I started this assignment thinking I would build an agent for looking up prediction markets in general. I began with Kalshi and Polymarket, and my initial implementation prompt asked Codex to keep them as two separate MCP servers so the agent could search either platform. I used that version and realized almost everything I asked it about was sports. I changed the product to focus on MLB, NFL, and college football games. That meant search had to understand team names and matchups, not just market terms or a ticker. I built the MCP tools around Kalshi's and Polymarket's free APIs, which describe sports markets differently. I had to adjust the searches so a team or matchup returned the right game.

The market tools answered what contracts were trading, but they could not tell me what was going on in the game. I built a sports-state MCP using ESPN's free API for live scores, then extended it with box scores, player stats, and play-by-play. I added Tavily afterward for injuries and other game news. At that point the goal had changed from finding a market to being able to ask about an in-progress game and get one report with the score, the players, both platforms' contracts, and current reporting. I connected those four servers through LangGraph so the agent could choose what the question needed and remember the game when I followed up.

I deployed the Gemini-backed agent to Cloud Run after local tests. It started four MCP subprocesses on every request and ran out of memory. I changed it to keep one set of sessions per instance and raised the limit to 1 GiB. Then I could test the same reports through the live URL.

## Verification narrative

I used one MCP-capable agent to try the tools on games I was watching. I asked it what was confusing to use, which searches missed results, and where it wasted calls or tokens. I passed its feedback to the implementation agent for fixes, then prompted it: "Write a new exam that makes the testing agent find a game and its markets, then grade its tool choices, response fields, and wasted calls." I gave the new exam back to the testing agent and used what it missed to decide what to fix next. The exam checked the calls and response fields it used, not just whether its final answer sounded right.

For repeatable checks, I saved provider fixtures and used scripted model decisions. Integration tests opened real stdio MCP sessions and checked `tools/list` and `tools/call`, including transport failures, tool errors, malformed responses, and session isolation. Live tests checked current provider behavior and tool selection. I tested the deployed service for cold and warm starts, recall, all four sources, and concurrent requests.

The biggest bug I found was in Tavily result filtering: it dropped relevant news, so the agent gave a confident but wrong answer. I had Claude Code reproduce the problem locally, fixed the filtering, and checked the corrected answer on Cloud Run.

## What I learned

I spent a lot of time building a watch feature with Telegram alerts, then cut it because background polling and messaging were outside this assignment. That taught me to catch scope creep earlier: the agents could build the feature, but I had to decide it did not belong in the submission. I also learned that a convincing answer and an HTTP 200 do not mean the MCP found the right evidence, so I have to inspect the tool calls and returned data.

## External services and code attribution

- I built the MCP servers using live data from the free Kalshi, Polymarket, and ESPN APIs.
- The Tavily provider's optional keyless-mode handling was adapted from <https://github.com/tavily-ai/tavily-mcp/blob/main/src/index.ts> so the project could use the same documented public access path. The source comment in `src/market_agent/providers/research.py` also records this attribution.
