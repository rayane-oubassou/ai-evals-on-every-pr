# Evals on every pull request — promptfoo + GitHub Actions

DevOps seminar demo · Rayane Oubassou · Thursday 3 December

A prompt is code. When someone changes it in a pull request, this repo automatically runs an **eval** (a test suite for LLM answers) and posts the before/after results on the PR. If too many tests fail, the check goes red.

## What's inside

| File | What it does |
|---|---|
| `prompts/support_bot.txt` | The prompt under test: ShopBot, a store support assistant |
| `promptfooconfig.yaml` | 4 test cases + assertions (exact checks and an LLM judge) |
| `.github/workflows/prompt-eval.yml` | Runs `promptfoo/promptfoo-action` on every PR that touches a prompt |

## Setup (once)

1. Get a free Gemini API key at https://aistudio.google.com/apikey
2. Repo → **Settings → Secrets and variables → Actions → New repository secret**
   Name: `GOOGLE_API_KEY` · Value: your key
3. Edit `prompts/support_bot.txt` on a new branch and open a pull request.

## Run locally

```bash
export GOOGLE_API_KEY=...
npx promptfoo@latest eval
npx promptfoo@latest view
```

## Sources

- promptfoo docs — GitHub Action: https://www.promptfoo.dev/docs/integrations/github-action/
- promptfoo-action README: https://github.com/promptfoo/promptfoo-action
- promptfoo docs — Google (Gemini) provider: https://www.promptfoo.dev/docs/providers/google/
