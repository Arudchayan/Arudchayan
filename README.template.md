{HERO_BANNER}

{PROOF_ROW}

<p align="center"><sub>Local speech systems · evaluation harnesses for small models · open to research engineering roles</sub></p>

## 01 · Selected research

### [ZONOS3-Mini-Vibrant](https://github.com/Arudchayan/zonos3-mini-vibrant)
<sub><code>PyTorch</code> · <code>GGUF</code> · <code>activation steering</code> · public · <a href="https://arudchayan.com/zonos">case study</a> · <a href="https://huggingface.co/spaces/ArudchayanMAN/zonos3-vibrant-podium">listen</a></sub>

Independent English edge TTS fine-tune of `Zyphra/ZONOS3-Mini` on raw ZAC-1 teacher tokens plus 12% CC-BY-4.0 speech, with a 25 KB Layer-9 steering pack and a 4 GB laptop evaluation.

> **Finding:** sampled EmergentTTS (`n=180`) WeSpeaker **0.7883 → 0.8406** (+0.0522; 39.2% of the 61B teacher gap, on training voices); Seed-TTS EN word errors **39 → 36** of 2,190. On a 4 GB RTX 3050: **0.22–0.26×** RTF p50, **0/3** reliability seeds passed the locked gate. Self-published report; whisper steering costs speaker similarity and the human pilot is `n=1`.

### [Turnwave](https://github.com/Arudchayan/Turnwave)
<sub><code>Python</code> · <code>evals</code> · public</sub>

Local speech-to-speech research on LFM2.5-Audio-1.5B: streaming audio, interruption handling, Silero VAD, and a replayable eval harness.

> **Finding:** final-block playback race **0/2,003 → {PROOF_TURNWAVE}** samples played, regression-tested.

### TraceScope
<sub><code>Python</code> · <code>evals</code> · private R&amp;D · write-up on request</sub>

Small-LM safety-monitor evals: judge seed variance, prompt brittleness, and embedding-monitor transfer limits.

> **Finding:** reassuring summaries blind every monitor tested — detection **{PROOF_TRACESCOPE}** across keyword, embedding, and 0.5B-judge monitors.

### AgentGate
<sub><code>Python</code> · <code>agent security</code> · private R&amp;D · write-up on request</sub>

Enforcement gate for agent file/email actions: allowlists, sensitive-pattern confirms, and measured block/legit rates.

> **Finding:** 2/2 exfiltration tasks blocked + 14/14 boundary cases = **{PROOF_AGENTGATE}**; every bypass logged beside its fix.

### WarningTime
<sub><code>Python</code> · <code>evals</code> · private R&amp;D · write-up on request</sub>

Trajectory-monitor metrics that separate detection from prevention.

> **Finding:** strict monitors raised false alarms on **3 of 47** benign trajectories; lenient monitors arrive up to **3 steps** late.

## 02 · Apparatus & tooling

**[adam-mcp](https://github.com/Arudchayan/adam-mcp)** · <sub><code>TypeScript</code> · <code>MCP</code> · <a href="https://www.npmjs.com/package/adam-mcp">npm</a></sub>
Local-first, read-only MCP server for University of Basel ADAM. SWITCH edu-ID stays in the browser. **npm 0.5.0** · 71 commits and 71 PRs in the last 30 days.

**[ResearchQuest](https://github.com/Arudchayan/ResearchQuest)** · <sub><code>React 19</code> · <code>Supabase</code> · <a href="https://rq.arudchayan.com">live demo</a></sub>
Scholarly workspace for papers, notes, ideas, a Today plan, Focus Studio, and DOI/Crossref import. **Live demo** · realtime Supabase workspace.

<sub>**Also shipped:** <a href="https://github.com/Arudchayan/overstay">overstay</a> v0.2.1 · <a href="https://baselcal.vercel.app">BASELCAL</a> · <a href="https://github.com/Arudchayan/ResumeBuilder">ResumeBuilder</a></sub>

## 03 · Field notes

<p align="center">{TEAM_SPRITES}</p>

**Seed {DAY_NUMBER}** · {ARCHETYPE_TITLE} · **{LEAD_POKEMON}** lead · {WEATHER_EMOJI} {WEATHER_NAME}
**Roster:** {TEAM_LIST}
**Quest:** {QUEST_TEXT}

<details>
<summary>Open the full trainer card — squad dossiers, type intel, gym log</summary>

### Squad dossiers

{TEAM_DETAIL_BLOCK}

### Type coverage &amp; defensive analysis

{TYPE_COVERAGE_BLOCK}

{WEAKNESS_ANALYSIS}

### Encounter of the day

<details>
<summary>{ENCOUNTER_SUMMARY}</summary>

<div align="center">
{RANDOM_POKEMON_ASCII}
</div>

- **Rarity Signal:** {ENCOUNTER_RARITY}
- **Type Signal:** {RANDOM_POKEMON_TYPES}
- **Height / Weight:** {RANDOM_POKEMON_HEIGHT} · {RANDOM_POKEMON_WEIGHT}
- **Abilities:** {RANDOM_POKEMON_ABILITIES}
- **Pokédex Insight:** {RANDOM_POKEMON_FLAVOR}
- **Encounter Telemetry:** {ENCOUNTER_SIGNAL}

</details>

### Gym log

{CHALLENGER_LIST}

### Poképaste export

Copy this to import the current team into Pokémon Showdown:

{POKEPASTE_LINK}

</details>

## 04 · Colophon

The README rebuilds itself daily in GitHub Actions: [`scripts/build_readme.py`](scripts/build_readme.py) picks a team from [`data/archetypes.json`](data/archetypes.json), fetches live stats from PokéAPI, renders the field-guide plate and radar cards through [`scripts/svg_generator.py`](scripts/svg_generator.py), and commits the result via [`.github/workflows/update-readme.yml`](.github/workflows/update-readme.yml). Issues titled `Challenge @...` trigger the gym-battle workflow. It is seeded from the date, re-runnable, and fully automated — the page is itself part of the portfolio.

## Contact

- **Email:** [arudchayan01@gmail.com](mailto:arudchayan01@gmail.com)
- **Website & case studies:** [arudchayan.com](https://arudchayan.com)
- **GitHub:** [@Arudchayan](https://github.com/Arudchayan)
- **LinkedIn:** [in/arudchayan](https://www.linkedin.com/in/arudchayan/)
- **Open to:** speech ML, research engineering, evaluation, and ML systems roles.
- **Best way to reach me:** email or a LinkedIn message.

---

<sub>README last rebuilt on {CURRENT_DATE}. The next daily rotation is generated by GitHub Actions.</sub>
