# cross-review setup

Read this when the user runs `/cross-review --setup`, or when there is no config file yet. Goal: the user presses
Enter once to accept the suggested config. You check, suggest and write the file; never make the user copy or edit one.

Every setup starts from scratch: the old config is not read and does not affect the suggestion.

**Language:** the texts below are in English. Ask and report in the user's language, following the language rule at
the top of SKILL.md (English if you cannot tell).

## 1. Check the machine (uses no tokens)

```bash
bash "<SKILL_DIR>/review.sh" --setup
```

It prints `OK` / `MISSING` / `UNKNOWN` lines, `USABLE=`, then `SUGGESTED:` (one `KEY=value` per line) or `STOP:`.

- `MISSING` tool (`git`, `gh`, `jq`, `perl`, `timeout`) or `gh not logged in` → give the install / login command
  (macOS: `brew install gh jq coreutils`, `gh auth login`), stop, write nothing.
- `UNKNOWN claude` → the login could not be determined; do NOT tell the user to log in yet. Run this step again in a clean
  environment: `env -i HOME="$HOME" USER="$USER" PATH="$PATH" TERM=xterm bash "<SKILL_DIR>/review.sh" --setup`.
  If that says `OK`, this session's environment confuses the CLI: tell the user it is a bug in the skill, stop, write
  nothing. If it is still not `OK`, ask the user to log in again.
- `STOP:` (fewer than 2 usable models) → give the login command for each `MISSING` model (`codex login`; agy: open
  `agy` to log in; Claude: `claude`, then `/login`), stop, write nothing. After logging in, they run
  `/cross-review --setup` again.

## 2. Ask exactly once

Use AskUserQuestion (without that tool, ask one question with the same 3 options). Header `Setup`, question:
"Use this config for cross-review?". Give the first option a `preview` that puts `SUGGESTED` in plain words:

```
Models: Claude + Codex  (Gemini off: agy is not logged in)
Claude: account <email from the OK claude line>
Effort: Claude medium · Codex medium · merge step low
Gemini: <GEMINI_MODEL>   ← only when gemini is used
```

Options, in this order:
1. `Use suggested (Recommended)`: write `SUGGESTED` right away.
2. `Change effort`: go to section 3.
3. `Change models or Claude account`: go to section 4.

## 3. Change effort

One AskUserQuestion with one question per model in use (header: the model name). `medium` comes first, marked `(Recommended)`:
- Claude, Codex: `medium` (default, balanced), `high` (more thorough, slower, costs more), `xhigh` (large PRs, or PRs that
  touch money or permissions), `low` (small PRs, quick).
- Gemini: effort is part of the model name. Ask only when the `agy models:` line has 2 or more models of the same
  family; the options are those models (at most 4, the suggested one first). Write the choice to `GEMINI_MODEL`.

## 4. Change models or Claude account

One AskUserQuestion:
- `Models`: "Which models should review?". First all of `USABLE` (Recommended); with 3 models, add the 3 pairs. With
  only 2 usable models, skip this question. Do not offer `MISSING` models; say in one line how to log in to turn them on.
- `Account` (only when Claude is used): "Which Claude account?". Options: `Keep <current email> (Recommended)` and
  `Another config folder` (the user types the folder under "Other"). With a folder, run
  `CLAUDE_HOME="<folder>" bash "<SKILL_DIR>/review.sh" --setup` to make sure it is logged in, then use its `SUGGESTED`.

## 5. Write the config

Pass every `SUGGESTED` line (changed to match the choices), each as one quoted argument:

```bash
bash "<SKILL_DIR>/review.sh" --write-config "CROSS_REVIEW_MODELS=claude codex" "CLAUDE_EFFORT=medium" …
```

The script checks the values, overwrites the config file and prints it. On `LỖI:` (error), fix
the argument it names and run it once more.

Tell the user in 2–3 lines: which models the next review runs and at which effort, where the file is, which models are
off and how to turn them on (log in, then `/cross-review --setup`). If started by `/cross-review --setup`, stop here; if
started from Step 0 of a review, continue with the review.
