# AGENTS.md

## What this is

This is the owner's GitHub profile repository. `README.md` is shown on the public profile page. It is public. There is no code, build or test.

## Layout

- `README.md`: the profile page text.
- `img/`: images for the profile.
- `.github/workflows/main.yml`: a scheduled "Waka Readme" workflow (daily, plus manual dispatch) that uses a `WAKATIME_API_KEY` repository secret.
- `.idea/`: editor project files.

## Commands

None. Preview the README by viewing it on GitHub or in any Markdown viewer.

## Rules for agents

- Do not change `README.md` unless the owner asks for that exact change. It is the public face of the profile. Show the proposed text first.
- Do not add personal details: no home town or address, family, health, private contact details, machine names, IP addresses or internal links. Only keep what the owner has chosen to publish.
- Do not change the workflow or its secret unless that is the task.
- Never commit secrets (keys, tokens, passwords, `.env` files).
- Never delete this repository or rewrite published history.
- Keep diffs small. Commit messages: short, imperative, say what changed.
