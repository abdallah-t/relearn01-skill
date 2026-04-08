# relearn01 — Audit Preparation Skill for Reboot 01

A Claude Code skill that helps Reboot 01 students prepare for project audits through deep, code-specific reflection.

Instead of memorizing answers, this skill forces you to **think critically** about the code you wrote — why you made certain decisions, what could break, and whether you truly understand the concepts behind your implementation.

## How It Works

### Phase 1: Generate Reflection Questions

The skill analyzes your actual code and generates 5-8 tough questions that go **deeper** than the audit questions. These questions reference your specific files, functions, and design decisions.

### Phase 2: Evaluate Your Answers

After you answer the questions, the skill evaluates each answer with strict, honest feedback. It identifies knowledge gaps and gives you a concrete action plan to prepare for the audit.

## Installation

### Option A: Clone and symlink (recommended)

```bash
git clone https://github.com/abdallah-t/relearn01-skill.git ~/.relearn01-skill
mkdir -p ~/.claude/commands
ln -s ~/.relearn01-skill/relearn01.md ~/.claude/commands/relearn01.md
```

The symlink approach lets you `git pull` to get updates (including new audit questions).

### Option B: Manual

1. Clone or download this repository
2. Copy `relearn01.md` to `~/.claude/commands/relearn01.md`
3. Keep the `audit-questions/` directory alongside the skill file (the skill reads audit data from it)

## Usage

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

If a project is not found in the local `audit-questions/` directory, the skill will automatically fetch it from GitHub.

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI installed and configured
- Internet access (only needed as fallback for projects not in the `audit-questions/` directory)
- Your project code in the current working directory

## Language Support

The skill supports generating questions and feedback in:

- English
- Arabic (العربية)

You choose your preferred language each time you run the skill.

## License

MIT
