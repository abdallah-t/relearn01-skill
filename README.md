# relearn01 — Audit Prep & Team Planning Skills for Reboot 01

Two Claude Code skills for Reboot 01 students:

- **`/relearn01`** — prepare for a project audit through deep, code-specific reflection on code you've already written.
- **`/replan01`** — plan and split work across a team **before** coding starts, with phased tasks and ASCII charts.

## /relearn01 — How It Works

Instead of memorizing answers, this skill forces you to **think critically** about the code you wrote — why you made certain decisions, what could break, and whether you truly understand the concepts behind your implementation.

### Phase 1: Generate Reflection Questions

The skill analyzes your actual code and generates 5-8 tough questions that go **deeper** than the audit questions. These questions reference your specific files, functions, and design decisions.

### Phase 2: Evaluate Your Answers

After you answer the questions, the skill evaluates each answer with strict, honest feedback. It identifies knowledge gaps and gives you a concrete action plan to prepare for the audit.

## /replan01 — How It Works

Run this in an empty project directory **before any code is written**. The skill:

1. Guesses the 01-edu project from the directory name and asks you to confirm.
2. Asks for the team members' names.
3. Fetches the project's subject README from the 01-edu repo.
4. Decomposes the work into concepts, tasks, and 3–5 WBS-style phases.
5. Splits the work using two hard rules:
   - **No more than 2 members on the same task** (one Primary, one Secondary pair partner).
   - **Every member must touch every concept at least once** across the project, so the whole team learns the whole project.
6. Generates four ASCII charts: a Gantt timeline, a dependency graph, a member-task ownership matrix, and a concept coverage map.
7. Writes a master plan at `./replan01/plan.md` plus one personal task file per member at `./replan01/{member-name}.md`.

## Installation

### Option A: Clone and symlink (recommended)

```bash
git clone https://github.com/abdallah-t/relearn01-skill.git ~/.relearn01-skill
mkdir -p ~/.claude/commands
ln -s ~/.relearn01-skill/relearn01.md ~/.claude/commands/relearn01.md
ln -s ~/.relearn01-skill/replan01.md ~/.claude/commands/replan01.md
```

The symlink approach lets you `git pull` to get updates (including new audit questions).

### Option B: Manual

1. Clone or download this repository
2. Copy `relearn01.md` and `replan01.md` to `~/.claude/commands/`
3. Keep the `audit-questions/` directory alongside the skill files (the skills read audit data from it)

## Usage — /relearn01

### Step 1: Generate reflection questions

Navigate to your project directory and run in Claude Code:

```
/relearn01
```

Claude will:

1. Auto-detect your project (and ask you to confirm)
2. Ask for your preferred language (English or Arabic)
3. Analyze your code deeply
4. Generate 5-8 tough reflection questions
5. Save them to `./relearn01/{project-name}-reflection.md`

### Step 2: Answer the questions

Open the generated markdown file and answer every question **in your own words**. Be thorough. Do not copy from the internet or AI — the point is to test YOUR understanding.

### Step 3: Get your evaluation

```
/relearn01 evaluate
```

Claude will evaluate each answer strictly, identify your knowledge gaps, and give you:

- Per-question verdicts (STRONG / ACCEPTABLE / WEAK / WRONG)
- Detailed analysis of what you got right and wrong
- Correct explanations for anything you got wrong
- Specific study recommendations
- An overall mastery assessment with a prioritized action plan

## Usage — /replan01

In an empty (or near-empty) project directory, run:

```
/replan01
```

Claude will:

1. Guess the project from the directory name and ask you to confirm.
2. Ask for the team size and member names.
3. Fetch the subject README from the 01-edu repo.
4. Decompose the work into concepts, tasks, and phases.
5. Split tasks between members using the two hard rules (no more than 2 owners per task; every member touches every concept).
6. Print four ASCII charts and write:
   - `./replan01/plan.md` — the master team plan
   - `./replan01/{member-name}.md` — one personal task list per member

Re-run `/replan01` at any phase checkpoint if scope changes — it will overwrite the files.

## Supported Projects

All 207 projects from the [01-edu/public](https://github.com/01-edu/public) repository are included in the `audit-questions/` directory, covering:

- **Go projects**: go-reloaded, ascii-art (all variants), groupie-tracker (all variants), forum (all variants), lem-in, net-cat, push-swap, my-ls, and more
- **Web/JS projects**: mini-framework, bomberman-dom, make-your-game, sortable, real-time-forum, social-network, and more
- **DevOps**: cloud-design, cloud-kube, play-with-containers, orchestrator, and more
- **AI/ML**: numpy, pandas, keras, neural-networks, nlp, and more
- **Cybersecurity**: active, passive, injector, web-hack, and more
- **Mobile dev**: Flutter projects (chess, hacker-news, movie-list, etc.)
- **Java projects**: buy-01, buy-02, neo4flix, nexus, and more
- **Blockchain**: nft-marketplace, payment-channel, decentralized-finance, and more
- **Gaming**: bomberman-dom, make-your-game, multiplayer-fps, and more

The skill fetches audit questions from the upstream 01-edu/public repo on GitHub as the primary source (so you always get the latest version), and falls back to the local `audit-questions/` directory if the network fetch fails.

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI installed and configured
- Internet access (audit questions are fetched from GitHub as the primary source; the local `audit-questions/` directory is used as an offline fallback)
- Your project code in the current working directory

## Language Support

The skill supports generating questions and feedback in:

- English
- Arabic (العربية)

You choose your preferred language each time you run the skill.

## License

MIT
