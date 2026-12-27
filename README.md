# quiz-me-skill

An AI skill that quizzes you one question at a time and gives hints instead of answers.

## Example

An illustration, not a recorded session.

```text
You: /quiz-me driving theory, road safety

AI: An ambulance is behind you with its siren on. What do you do?

You: just tell me

AI: No worries. Smaller question: what does the ambulance need from the cars in front?
```

## What it does

- Asks one question, then waits for your answer.
- If you're wrong or stuck, gives a hint and lets you try again.
- Doesn't hand over the answer when you ask for it.
- When you say "stop", lists what you got right, what you missed and what to look up.

## Install

### Option 1: ask your AI

Paste this into your AI tool:

```text
Install the quiz-me skill for me.

1. Download https://raw.githubusercontent.com/ikeawesom/quiz-me-skill/main/skills/quiz-me/SKILL.md exactly as it is, and show me what it says.
2. Pick the skills folder for the tool you are: Claude Code uses ~/.claude/skills/. Codex, Cursor, Antigravity and Gemini CLI use ~/.agents/skills/. If you are something else, stop and ask me.
3. If that folder already has a skill called quiz-me, stop and tell me. Don't overwrite it.
4. Wait for my OK, then save it as quiz-me/SKILL.md inside that folder.
5. Check that it worked, and tell me how to run it and if I need to restart.
```

### Option 2: by hand

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, Antigravity CLI, Gemini CLI | `~/.agents/skills/` |

macOS or Linux:

```bash
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: skills="$HOME/.agents/skills"
skills="$HOME/.claude/skills"
git clone https://github.com/ikeawesom/quiz-me-skill.git
mkdir -p "$skills"
if [ -e "$skills/quiz-me" ]; then echo "quiz-me already exists - nothing copied"; else cp -R quiz-me-skill/skills/quiz-me "$skills/quiz-me"; fi
```

Windows PowerShell:

```powershell
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: $skills = "$HOME\.agents\skills"
$skills = "$HOME\.claude\skills"
git clone https://github.com/ikeawesom/quiz-me-skill.git
New-Item -ItemType Directory -Force $skills | Out-Null
if (Test-Path "$skills\quiz-me") { "quiz-me already exists - nothing copied" } else { Copy-Item -Recurse quiz-me-skill\skills\quiz-me "$skills\quiz-me" }
```

Then start a new session. If the skill does not show up, restart the tool.

### Option 3: any chatbot

Open [SKILL.md](skills/quiz-me/SKILL.md), copy everything below the second `---` line, and paste it into ChatGPT, Gemini, Claude.ai or another AI chatbot. Then type `/quiz-me` and your request in the same message. It only needs what you type, so it works in a chat window.

## Use

Run it with your topic or your notes. Say "stop" for the list of what you missed.

| Tool | How to run it |
|---|---|
| Claude Code | `/quiz-me` |
| Codex | `$quiz-me`, or pick it from `/skills` |
| Cursor | type `/`, then pick `quiz-me` |
| Antigravity CLI | `/quiz-me` |
| Gemini CLI | ask for the quiz-me skill by name |

## Update

Paste this into your AI tool:

```text
Download https://raw.githubusercontent.com/ikeawesom/quiz-me-skill/main/skills/quiz-me/SKILL.md and show me how it differs from my installed quiz-me skill (Claude Code: ~/.claude/skills/quiz-me/SKILL.md. Codex, Cursor, Antigravity and Gemini CLI: ~/.agents/skills/quiz-me/SKILL.md). Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `quiz-me-skill` folder, move your old `quiz-me` folder out of your skills folder to somewhere safe as a backup, then run the copy command again.

## Uninstall

Delete the folder `quiz-me` from your skills folder (`~/.claude/skills/quiz-me` or `~/.agents/skills/quiz-me`).

## Works with

| Tool | Status |
|---|---|
| Claude Code | Tested - first reply only, see CHANGELOG |
| Codex | Should work - follows its published skills format, not tested yet |
| Cursor | Should work - follows its published skills format, not tested yet |
| Antigravity CLI | Should work - follows its published skills format, not tested yet |
| Gemini CLI | Should work - follows its published skills format, not tested yet |
| ChatGPT, Gemini chat, Claude.ai and other chatbots (pasted text) | Should work - follows its published skills format, not tested yet |

## Limits

- The AI can get facts wrong, and rules differ between countries. Check your official handbook or notes.
- An easier hint is often multiple choice, which you can guess.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

## Made by

Made by Ike Lim - ikelim.dev
