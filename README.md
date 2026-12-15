# SportsWatch

SportsWatch combines sports results, prediction-market information, and game news in a sourced research brief. It supports MLB, NFL, and NCAA Division I football, with follow-up questions that retain the context of the same game.

Following a matchup often involves checking a score feed, reading roster news, and reviewing market contracts separately. Those sources can refer to different dates or game instances even when they name the same teams. SportsWatch checks the matchup before bringing the information together and retains the time associated with each observation.

## Game research

The assistant handles focused questions about scores, box scores, player statistics, and recent plays. A broader request can combine those details with reporting about the matchup, including roster moves and other developments relevant to the game.

A game brief keeps the sporting result, market information, and reporting distinguishable. Sources support the individual claims, and missing information remains visible in the answer. A follow-up can narrow the discussion to a player, a reported development, or a specific contract without requiring the full matchup to be repeated.

## Market comparisons

SportsWatch finds Kalshi and Polymarket contracts associated with a game and presents their prices alongside the conditions that govern settlement. Coverage focuses on full-game winner contracts.

Contract comparisons consider the named outcome, game scope, rescheduling window, and cancellation treatment. Two contracts can show similar prices while handling a postponed or canceled game differently. The assistant identifies those differences and leaves a comparison unresolved when the supplied rules are incomplete or unclear.

A completed game and a settled contract are separate events. SportsWatch preserves that distinction when explaining a result or comparing markets.

## Example research flow

A reader following a Yankees game could begin with:

> Summarize the latest Yankees game. Include the box score, Kalshi and Polymarket contracts, and relevant roster news.

The resulting brief can support narrower follow-ups:

> What did the roster reporting say about the lineup?

> Do the two market contracts use the same cancellation rules?

The conversation moves from a general game summary to the evidence behind a specific detail. Each answer remains tied to the identified game and the available sources.

## Product scope

SportsWatch provides read-only research. It does not place trades, access betting accounts, produce betting picks, or generate its own win probabilities. Its role is to organize the available game and market evidence and explain where sources agree, differ, or leave a question unanswered.

---

Built by Rylan Wade. [Developer notes](AGENTS.md).
