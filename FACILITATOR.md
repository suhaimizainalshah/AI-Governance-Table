# Facilitator guide — AI Governance Table

A practical run-of-show for running the simulation in a workshop. The console handles the numbers; you handle the conversation.

## Before the session

1. **Open the console** on the device you will project or share: the live link, or `index.html` from a download. It works offline, so a flaky venue connection is not a problem.
2. **Decide the room setup.** One shared screen with teams calling out choices works best for discussion. If teams have their own devices, they can read the options there — but choices are entered on the console, so agree who holds it (usually you, the facilitator, taking each team's pick in turn).
3. **Check the timer settings.** Defaults are 2 minutes per round and 3 minutes for the discussion pauses on rounds 2, 3 and 5. For a group that likes to talk, raise the discussion pause to 5 minutes. The timer never forces a reveal — it is a pacing aid, not a deadline.
4. **Optional: set a session seed** (e.g. `workshop-1`). The same seed gives the same outcome ranges, so you can compare two groups' sessions, or repeat a session for research. Leave it blank for a fresh random session.

## Run-of-show (60–90 minutes)

### 1. Setup and rules — 10 minutes

- Pick **3–5 countries**. Watch the seats fill around the table as you choose, and rename the teams if you like (country names, team colours, or the fictional archetypes as they are).
- Read the line on the setup screen aloud: *“If you’re not at the table, you’re on the table.”* Then the gloss: in AI governance, the countries that don’t help write the rules end up governed by them.
- Read the win condition aloud: **the highest Governance Index after 5 rounds wins — not the most Capacity.** The Governance Index averages Safety, Trust and Capacity.
- Explain the three things that surprise people:
  - Choices are **secret** until the reveal. The panel shows "locked in", never the option.
  - Option **D is always a secret deal** with another country. If both sides honour it, both gain. If one side betrays it, the betrayer gains more and the betrayed loses. Promises made aloud are never binding — they appear as cards on the table, and they can still be broken.
  - The same choice does not always give the same result. Outcomes resolve inside hidden ranges, like real policy consequences.

### 2. Play — 25–35 minutes

For each round:

1. **Read the scenario aloud**, then read the "Discuss" prompt. Give the room a moment. The grounding line under the scenario tells the room which real record the dilemma is paraphrased from — name it, so the game stays honest about its sources.
2. **Negotiation rounds (2, 3 and 5)** open with a discussion pause. Let teams talk and make pledges out loud. Jot pledges in the box provided — they appear as cards on the table, and you will use them in the debrief. Click **Begin choosing** when the room is ready (or let the timer run out).
3. **Each country picks one option.** If a team picks D, ask them to name their partner — quietly, not aloud.
4. **Reveal.** Click **Reveal outcomes** and read the log with the room. The log shows each choice's actual delta breakdown and why it happened, including whether a betrayal roll fired. The seats on the table flash with each country's change, and the region's Governance Index in the middle of the table moves. Let reactions land before moving on.
5. **Between rounds**, name one thing you noticed ("Meranti's Trust dropped 8 points — what happened there?") and move on. Keep the pace; the debrief is where the learning lands.

**Round 3 deserves a slower pace.** It is the centrepiece: every state has named a market surveillance authority, but half have never done anything. Before the reveal, ask the room what a regulator is worth if it has never acted. After the reveal, ask who funded enforcement and who free-rode — that is the designation-versus-resourcing gap, and it is the most original idea in the game.

Facilitator controls, bottom of the round bar:

- **Lock choices** — freezes the panels (useful when a team keeps changing its mind, or during the reveal).
- **Back one round** — undoes the last resolved round, including its outcomes. Use it if a team mis-clicked or the room wants to replay a round.
- **Skip round** — advances without resolving, if you are short on time. Skipped rounds are marked in the choice history and the export.
- **New session** — clears everything and starts over.

### 3. Debrief — 20–30 minutes

Do not skip this. The game is the setup; the debrief is the learning.

1. **Open with the facilitation question** (shown on the debrief screen):
   > "Was there a moment where the choice that protected your country also left the region less safe, and what does that tell us about how real AI governance gets made?"
2. **Go country by country** through the per-country stories: who betrayed, who was betrayed, whose trust collapsed, who stayed steady. Ask the team what they were thinking at the time.
3. **Use the choice history table.** Pick one round and ask: did anyone's choice change because of what another country did? Did a promise made in a negotiation round survive the reveal? Check the pledge cards against what actually happened.
4. **Name the designation-versus-resourcing gap explicitly.** Ask the room: after round 3, who in the room would trust a regulator that has never acted? Connect it to the real world — the EU tracker's market surveillance table records designation, not resourcing, and that gap is where enforcement actually lives or dies.
5. **Ask the room: "What surprised you most?"** Type one line of the group's answer into the box. It is saved with the session and included in the exports.
6. **Close with the win condition.** The winner is the country that balanced all three pillars. Name what the winning country did differently — usually it is the one that refused the fastest option at least once.

Then, if you want a record: **Download results (CSV or JSON)**, **Copy summary**, or **Print debrief handout** (a clean one-page handout with the standings, stories, facilitation question and feedback).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| A team picked the wrong option | Click **Change choice** on their panel before the reveal, or use **Back one round** after it. |
| The page was refreshed mid-game | Reopen it: the session is saved in the browser. Click **Resume saved session** on the setup screen. |
| A team cannot see the options on the projector | Turn on **Presenter** mode (top right): large type, high contrast, and panels hidden until reveal. |
| The room is stuck on a collusion pick | Option D needs a partner selected from the dropdown under the panel. If a team does not want to collude, they can pick A, B or C instead. |
| You want to compare two groups | Run both with the same **session seed** — the outcome ranges will match, so differences come from choices, not luck. |
| The game shows an old version after an update | The page is a single file; a hard refresh (Ctrl/Cmd + Shift + R) loads the new one. Sessions are stored per browser, not per version. |
| Printing shows the whole console | Use **Print debrief handout** — it prints only the handout, not the controls. |

## Adapting the content

The five scenarios live in `scenarios.json`, documented inside the file. You can rewrite dilemmas, change the ranges, or add local context (a real regulator, a real incident) without touching code. Keep the `source` grounding line honest: every scenario should paraphrase a real record, and the source should say which one. If you run the game from a single uploaded HTML file (itch.io), the embedded copy of the scenarios is used instead — so if you adapt the content, export the file from the repo rather than re-uploading the old one.
