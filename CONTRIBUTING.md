# Contributing

This is a small hackathon project. Issues and pull requests are welcome, though replies may be slow.

## Set up

You need Node.js 22 or newer and Docker.

```bash
cp .env.example .env
npm ci
docker compose up -d got-db
set -a; . ./.env; set +a
npm run dev
```

The web app runs at http://localhost:3000. The iOS app needs Xcode 26; see [apps/ios/CLAUDE.md](apps/ios/CLAUDE.md).

## Run the checks

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

These are the same steps CI runs on web changes.

## Make a change

1. Fork the repo or create a branch off `main`. Do not push to `main` directly.
2. Keep the change small and focused.
3. Run the checks above.
4. Open a pull request and fill in the template.
5. A pull request needs one approving review before it can merge.

## Commit messages

Use a short prefix, then a plain description, as in the history: `docs: correct sticker attribution`, `fix(ios): stop a posted piece rendering twice`.

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.
