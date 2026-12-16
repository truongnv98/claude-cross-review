# cross-review

English | [Tiếng Việt](README.vi.md)

A Claude Code plugin that reviews a GitHub PR with **3 models**: Claude, Codex and Gemini (via `agy`).

1. Each model reviews the PR independently, in parallel.
2. The findings are merged into one list, noting which model found each issue.
3. Every model rechecks the whole merged list (CORRECT / WRONG / PARTLY + `file:line` evidence).
4. Issues where the models reach different conclusions get exactly one debate round.
5. Your Claude Code session writes the final summary: issues by severity, the cause in plain words,
   and whether the fix belongs in app logic, UI or the API.

A model that is not logged in, out of quota or failing is dropped (with the reason). If fewer than
2 models are left, the review stops. All models are read-only: Claude only gets read tools, Codex runs
with `--sandbox read-only`, and agy runs with `--sandbox` and a list of allowed read commands.

> The final summary and the setup questions are in the language you use with Claude Code (English by default). The internal prompts sent to
> the models are in Vietnamese.

## Install

In Claude Code:

```
/plugin marketplace add truongnv98/claude-cross-review
/plugin install cross-review@cross-review
```

Update to a new version: `/plugin marketplace update cross-review`.

### Requirements

| Tool | Used for | Install (macOS) |
|---|---|---|
| `gh` (after `gh auth login`) | fetch the PR, diff and comments | `brew install gh` |
| `git`, `jq`, `perl` | data handling | `brew install jq` |
| `timeout` | time limit per step | `brew install coreutils` |
| `claude` (logged in) | Claude reviewer | comes with Claude Code |
| `codex` (after `codex login`) | Codex reviewer | see the Codex CLI docs |
| `agy` (logged in) | Gemini reviewer | see the Antigravity CLI docs |

If `claude`, `codex` or `agy` is missing, that model is skipped; at least 2 of the 3 are needed.

### Configuration

The first time you run `/cross-review`, or any time you run `/cross-review --setup`, Claude checks your
machine (uses no tokens): missing tools, whether the 3 CLIs are logged in, and which Gemini models you have.
It then shows one suggested setup (usable models, Claude account, effort) that you accept with Enter. To change
effort or drop a model, pick another option in the same question. The config is written to
`~/.config/cross-review/config.env`. Each setup starts from
scratch and overwrites the old config. You never have to edit the file; if you want to, see `config.example.env`.

If one CLI's login expires (for example agy), run `/cross-review --setup` again: that model is turned off in
`CROSS_REVIEW_MODELS`, so reviews no longer check or wait for it. Log in again and rerun setup to turn it back on.

You can change: which models are used, model and effort for each reviewer, timeouts, a separate Claude config directory
(for example a work account), and a required Claude login email. The file stays on your machine, not in the repo.

Effort defaults to `medium` (Claude, Codex) and `gemini-4-neon-medium` on purpose, to save quota: `high`
costs several times more. For a large PR that needs a deeper look, raise it for that run, e.g.
`CROSS_REVIEW_CLAUDE_EFFORT=high CODEX_EFFORT=high GEMINI_MODEL=gemini-4-neon-high`, or set it in `config.env`.

## Usage

Open Claude Code in the repository you want to review, then:

```
/cross-review 123
/cross-review https://github.com/org/repo/pull/123 focus on network error handling
/cross-review https://github.com/org/api/pull/874 https://github.com/org/web/pull/91
```

Related PRs (e.g. a backend PR and the frontend PR that uses it) can be reviewed together in one run: every
model reads all PRs, checks where they meet (response fields, pagination, error codes, deploy order), and
you get one merged list where each `file:line` is prefixed with its repo. Open Claude Code in the repo of
the first PR; the other repos are found among sibling folders by their `origin` remote, or set
`CROSS_REVIEW_REPOS="org/web=/path/to/web"`.

The review runs in the background, about 10–40 minutes depending on the PR size. Intermediate files are
in `$TMPDIR/cross-review-<PR number>/` (several PRs: `cross-review-<N1>-<N2>/`, one subfolder per PR). The plugin never posts anything to GitHub.

If the PR description mentions a Jira key and your Claude Code session has the Atlassian MCP, the ticket
is read as extra context.

## Notes

- The PR's code is sent to all 3 providers (Anthropic, OpenAI, Google). Check your company's data
  policy, and turn off "use my data for training" on your accounts if needed.
- Every call uses the official CLIs with your own accounts: no hidden APIs, no quota probing.

## License

MIT
