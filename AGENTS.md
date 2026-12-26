# AI agent guidelines

## Project

**github-readme-stats** is a service that draws cards as SVG: GitHub stats, top languages, pinned repos, gists and WakaTime. It runs on Node and Vercel, at https://github-readme-stats.nixrajput.com. The profile README of nixrajput shows its cards.

Most of the code is by Anurag Hazra and other contributors of [anuraghazra/github-readme-stats](https://github.com/anuraghazra/github-readme-stats). Change as little of it as possible, so that a sync with the original stays easy.

## Rules

1. Keep every license text, copyright line and credit to the original authors, in `LICENSE`, `package.json`, the README and the code.
2. A merge into `master` deploys to production. A broken deploy breaks the profile page.
3. A card must look the same after an update. If a change is not meant to change the cards, compare the SVG text from before and after. The packages that reach a card are `axios`, `emoji-name-map` and `word-wrap`.
4. Escape every text from GitHub, WakaTime or the URL before it goes into an SVG. Use `encodeHTML` from `src/common/html.js`.
5. `api_domain` of the WakaTime card sets the host of a request from the server. Accept only the hosts in `src/fetchers/wakatime.js`.
6. The environment variable `CACHE_SECONDS` wins over every cache limit in `src/common/cache.js`. Leave it unset, unless you want to replace all of them.
7. An expired token shows up on the card as a problem with the rate limit. Look at `/api/status/pat-info` first.
8. Never call GitHub or WakaTime in a test. The tests use `axios-mock-adapter`.

## Versions of Node

`engines.node` in `package.json` sets the Node version on Vercel. CI reads `.nvmrc`. Change both together, and the version in `.devcontainer/devcontainer.json`.

## Checks

```bash
npm ci
npm test
npm run lint
npm run format:check
```

CI runs all of them. The pre-commit hook runs the tests, the linter and Prettier.

## CI

- The job `build` in `.github/workflows/ci.yml` is the required check. Do not rename it.
- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`.
- Set `persist-credentials: false` on each checkout.
- Never use `pull_request_target`.
- `overrides` in `package.json` hold fixed versions of `glob`, `minimatch` and `parse5` for Jest. Only the tests use them. Remove an override when Jest itself asks for a fixed version.

## Conventions

- Write Conventional Commits. Use the imperative, at most 50 characters and no trailing period. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message.
- This repo has no changelog and no releases. Nothing reads the version in `package.json`.
- Write one line per paragraph and per list item in Markdown. Never wrap a paragraph at a fixed column.
- Never use an em dash. Use a hyphen or two sentences.
- Write comments that explain why, not what.
