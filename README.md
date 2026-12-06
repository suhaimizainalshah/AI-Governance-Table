![AI Governance Table — a facilitated AI governance negotiation for 3–5 players](assets/banner.png)

# AI Governance Table

> *“If you’re not at the table, you’re on the table.”*
>
> In AI governance, the countries that don’t help write the rules end up governed by them.

**A facilitated AI governance negotiation simulation for 3–5 players, designed for workshops.**

An educational simulation, not a forecast: the countries, dilemmas and outcomes are invented to prompt discussion.

Three to five teams each lead a fictional country in the Meranti Compact through five rounds of AI governance dilemmas: a synthetic video before an election, a compute cutoff, regulators with no resources, a data border, and the final vote on one framework or eleven. Every country starts equal. The winner is not the most powerful — it is the country with the highest **Governance Index**, the average of Safety, Trust and Capacity.

No accounts. No server. No data leaves the room: the whole game is a single web page that runs offline in the browser.

**Play it now:** https://aibenar.dev/AI-Governance-Table/
**Also on itch.io:** https://suhaimizs.itch.io/ai-governance-table

## Who it is for

- **Facilitators and trainers** running workshops on AI governance, policy, or international negotiation — in international organisations, civil service training, universities, youth programmes, or community settings.
- **Educators** teaching AI policy, governance, or public policy, who want a 60–90 minute activity that makes trade-offs tangible instead of theoretical.
- **International organisations and their partners** — the game is built around the same tensions real AI governance involves: what protects one country can leave the region less safe, and a regulator that exists only on paper governs nothing. It works in English today, and every interface string lives in one `STRINGS` object at the top of the script, so translating it is a single-file job. See `FACILITATOR.md` for a run-of-show and `MULTIPLAYER.md` for the planned multiplayer phase.

## In play

![Set up: the table fills with seats as countries join](assets/screenshot-setup.png)

![Round 3 revealed: the centrepiece round, delta chips, Governance Index sparklines, betrayal tags and the round log](assets/screenshot-reveal.png)

![Debrief: the facilitation question, final standings and each country's story](assets/screenshot-debrief.png)

## The table

The round table is the centre of the game, and it is drawn in code. On setup, seats appear and fill around the table as countries join — three, four or five, matching the players. During play, each country's token sits at its seat with its Governance Index; when outcomes are revealed, the seats flash with the round's change and the region's Governance Index updates in the middle of the table. Pledges made aloud in a negotiation round appear as cards on the table — and, like all pledges here, they are not binding.

## The pedagogy, in two paragraphs

AI governance rarely fails because people do not understand the technology. It fails because the incentives pull apart: a rule that protects one country can leave the region less safe, a regulator named on paper with no staff or budget governs nothing, and a promise made at the table does not always survive the reveal. The simulation puts players in the seat of fictional national leaders facing exactly that tension. Every round offers a genuinely tempting option that trades away safety or trust for advantage, alongside slower options that hold the region together. Because the win condition scores the region's balance rather than any one country's power, the game makes visible what standard negotiation thinking often hides — that winning your round and governing well are not the same thing.

The learning happens in the debrief, not in the score. Choices are made in secret and revealed together, so the room sees who chased quick advantage and who held the line. Option D in every round is a collusion play — a secret deal with another country that can be honoured or betrayed — which turns abstract talk about trust and cooperation into something the group has just lived through. Round 3, the centrepiece, is the designation-versus-resourcing gap: every state has named a market surveillance authority, but half have never done anything. The console ends with a facilitation question, a per-country story of what happened, and a printable handout, so the conversation the game starts is the point of the game. The session arc — decide, see the consequences, reflect together — follows the experiential learning cycle, and the token dynamics draw on systems thinking about stocks, flows and feedback (see References).

## References

The simulation's design draws on these sources. Every link was verified live on 2 December 2026.

- Regulation (EU) 2024/1689 of 13 June 2024 (EU AI Act), Articles 5, 50 and 99 — the transparency duties, the prohibited practices, and the fines. Article 50(2) requires machine-readable marking of AI-generated content; the grace period for pre-existing systems ended 2 December 2026: [eur-lex.europa.eu/eli/reg/2024/1689/oj](https://eur-lex.europa.eu/eli/reg/2024/1689/oj).
- Regulation (EU) 2026/1744 of 8 July 2026 (Digital Omnibus on AI), amending the AI Act as regards the simplification of its implementation: [eur-lex.europa.eu/eli/reg/2026/1744/oj](https://eur-lex.europa.eu/eli/reg/2026/1744/oj).
- UNESCO (2021). *Recommendation on the Ethics of Artificial Intelligence.* The global ethics framework behind the game's values: [unesco.org/en/artificial-intelligence/recommendation-ethics](https://www.unesco.org/en/artificial-intelligence/recommendation-ethics).
- OECD (2019, updated 2024). *OECD AI Principles.* The five values-based principles for trustworthy AI: [oecd.ai/en/ai-principles](https://oecd.ai/en/ai-principles).
- Suhaimi Bin Zainal Shah. *ASEAN AI Governance Tracker* — 69 incidents / 92 responses / 104 instruments, plus a Compute tab (20 sites / 12 measures). The source of the compute, data-flow and incident scenarios: [suhaimizainalshah.github.io/ASEAN-AI-Governance-Tracker](https://suhaimizainalshah.github.io/ASEAN-AI-Governance-Tracker/).
- Suhaimi Bin Zainal Shah. *EU AI Governance Tracker* — 18 incidents / 33 responses / 68 instruments, including the Market surveillance authorities table (14 in force, 8 bills, 5 not tracked). The source of the synthetic-media and designation-versus-resourcing scenarios: [suhaimizainalshah.github.io/EU-AI-Governance-Tracker](https://suhaimizainalshah.github.io/EU-AI-Governance-Tracker/).
- Kolb, D. A. (1984). *Experiential Learning: Experience as the Source of Learning and Development.* Prentice Hall. The experiential learning cycle behind the decide–reveal–debrief arc: [learningfromexperience.com](https://learningfromexperience.com/).
- Meadows, D. H. (2008). *Thinking in Systems: A Primer* (D. Wright, Ed.). Chelsea Green Publishing. ISBN 978-1603580557. The systems-thinking lens behind the token dynamics — stocks, flows, feedback and leverage points: [penguinrandomhouse.com](https://www.penguinrandomhouse.com/books/801035/thinking-in-systems-by-donella-meadows/).
- Axelrod, R. (1984). *The Evolution of Cooperation.* Basic Books. The iterated prisoner's dilemma, tit-for-tat, and the shadow of the future behind the betrayal mechanic.
- Farrell, J., & Rabin, M. (1996). "Cheap Talk." *Journal of Economic Perspectives*, 10(3), 103–118. Why non-binding pledges can coordinate players whose interests align, and change nothing when they do not: [doi.org/10.1257/jep.10.3.103](https://doi.org/10.1257/jep.10.3.103).
- Fisher, R., & Ury, W. (1981). *Getting to Yes: Negotiating Agreement Without Giving In.* Houghton Mifflin. Principled negotiation: interests over positions, and the BATNA.
- Ostrom, E. (1990). *Governing the Commons: The Evolution of Institutions for Collective Action.* Cambridge University Press. The eight design principles behind the pooled options.
- Acharya, A. (2014). *Constructing a Security Community in Southeast Asia: ASEAN and the Problem of Regional Order.* 3rd ed. Routledge. The ASEAN Way behind the consensus round.

## How to run a workshop

Full run-of-show in [`FACILITATOR.md`](FACILITATOR.md). The short version:

| Block | Time | What happens |
| --- | --- | --- |
| Setup and rules | 10 min | Open the page, pick 3–5 countries, rename teams if you like, start |
| Play (5 rounds) | 25–35 min | Read each scenario aloud, run the discussion pauses on rounds 2, 3 and 5, reveal outcomes together |
| Debrief | 20–30 min | Facilitation question, per-country stories, choice history, "What surprised you most?" |

Before play, or with the debrief, read the [background reading](background-reading.html): why the game works the way it does, what it gets right about real negotiations, and where it simplifies. Running a workshop? The [facilitator guide](facilitator.html) is the full run-of-show, also in the repo as [`FACILITATOR.md`](FACILITATOR.md).

One device runs the console; teams call out choices, or each team reads from a shared screen. The console works on a projector (presenter mode: large type, high contrast, choices hidden until reveal), on laptops, and on phones.

## How to play

1. Open `index.html` — or the live link above — in any modern browser.
2. Choose how many countries play (3–5), watch the seats fill around the table, rename the teams, optionally set a session seed and round timers, and start.
3. Each round, every country secretly picks one option (A–D). Option D is a collusion play: pick a partner country. If both sides honour the deal, both gain; if one side betrays it, the betrayer gains more and the betrayed loses.
4. The facilitator clicks **Reveal outcomes**. Outcomes resolve inside hidden ranges, so the same choice never produces identical results twice — just like real policy consequences.
5. After 5 rounds, the debrief screen shows the final standings, each country's story, a full choice history, and a feedback prompt. Export the session as CSV or JSON, copy a text summary, or print the debrief handout.

## What is new in this build

AI Governance Table adapts the ESD Systems at Play engine ([systems-in-play](https://github.com/suhaimizainalshah/Systems-in-play)) to AI governance, and adds:

- **The table** — a round negotiation table drawn in code. Seats fill in as countries join; tokens sit at their seats during play; the region's Governance Index sits in the middle; pledges appear as cards on the table.
- **A new scoring model** — Safety, Trust and Capacity, with the Governance Index as their average. The region wins or loses together.
- **Five new scenarios** — each paraphrased from a real record in the ASEAN and EU AI Governance Trackers or the EU AI Act, with a grounding line shown under the dilemma. Round 3, the designation-versus-resourcing gap, is the centrepiece.
- **Secret ballot** — choices show as "locked in", never the option, until the reveal.
- **Facilitator controls** — per-round countdown timer (configurable), pause, lock/unlock, go back one round, skip a round.
- **Animated reveal** — count-up numbers and delta chips per token, announced to screen readers.
- **Governance Index sparklines** — one small trend chart per country, no chart library.
- **Choice history** — a per-country timeline of every choice, visible in the debrief.
- **Debrief upgrade** — the facilitation question, per-country stories (betrayals, collapses, steady hands), a printable handout.
- **Export** — the session downloads as CSV and JSON (choices, deltas, standings, feedback) for facilitators and researchers.
- **Save/resume** — the session persists in the browser; a refresh does not lose the game.
- **Onboarding** — the setup screen explains the game, the learning objectives, timing, group size and the facilitator's role.
- **Custom names, seeded sessions, presenter mode, offline fonts** — and all UI strings in one `STRINGS` object for translation.

See `scenarios.json` for the content model: the five scenarios live in a separate, documented JSON file so facilitators can adapt them without touching code. The page still works standalone — if the JSON cannot be fetched (for example on itch.io, where only one HTML file is uploaded, or from `file://`), it falls back to an embedded copy.

## Host it yourself

**GitHub Pages (recommended):** fork this repo, go to Settings → Pages, and choose "Deploy from a branch" with the `main` branch and the root folder. The game is live at `https://<your-username>.github.io/ai-governance-table/`. No build step, no server.

**Offline:** download `index.html` and open it in a browser. Everything is inline except `scenarios.json`, which the page falls back from gracefully — the game is fully playable with no network at all.

**itch.io:** upload `index.html` as an HTML5 project. The embedded copy of the scenarios is used automatically.

## Customise the scenarios

Edit `scenarios.json`. Each scenario has a title, a dilemma description, a one-line discussion prompt, a `negotiation` flag (true opens a discussion pause), a `source` grounding line, and exactly four options (A–D) with token-delta ranges `[min, max]`. Set `collude: true` on an option to make it a secret deal, with `betrayBonus` (what the betrayer gains) and `betrayedPenalty` (what the betrayed loses). The format is documented inside the file. Keep the token keys (`safety`, `trust`, `capacity`) unchanged — the game code depends on them.

## Multiplayer

Phase 2 adds an optional room server: the facilitator creates a room, players join on their own phones by code or link and pick privately, and the console reveals. The static single-file game stays the core, so it keeps working on GitHub Pages and itch.io with no server. See [`MULTIPLAYER.md`](MULTIPLAYER.md) for the design.

## Licence

- **Code (index.html and tooling):** MIT — see [`LICENSE`](LICENSE).
- **Scenario content (`scenarios.json`, in-game text):** CC BY 4.0 — you may adapt and share it, with attribution to AI Governance Table.

## Credits

Designed and built by [Suhaimi Bin Zainal Shah](https://aibenar.dev/) — educator, former Singapore Ministry of Education teacher and educational technology officer, MSc International Social and Public Policy (LSE, Distinction). An independent project, inspired by his MSc studies and his ASEAN and EU AI Governance Trackers — not an LSE project, and not a consortium project. The simulation grew out of the conviction that AI governance is learned by negotiating, not by being told.
