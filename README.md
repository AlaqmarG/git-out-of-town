# Git Out of Town

![Git Out of Town cover](docs/assets/brand/devpost-cover-1200.png)

A shared AR graffiti map, made for a hackathon (SummerHacks 2026). You draw or pick a sticker in the iOS app, place it on a real surface, and it shows up on a public web map. Anyone can view the map without an account. Painting needs the iOS build.

## How it works

- iOS app (SwiftUI, ARKit): PencilKit drawing and a 36-sticker pack. On LiDAR iPhones it uses the scene mesh; other iPhones use plane detection. Placement can use a printed marker, an ARWorldMap scan, or GPS.
- Web app (Next.js, MapLibre over OpenFreeMap tiles): shows pieces on a map, and a `/data` page with stats.
- PostgreSQL stores the pieces and pushes new ones to open maps over Server-Sent Events.
- Freehand art posts right away. If a `REPLICATE_API_TOKEN` is set, an optional Replicate step restyles and weathers it afterwards.
- Of the 36 stickers, 18 were generated with Reve (prompts in `docs/reve-prompts-used.md`) and 18 come from the procedural renderer in `scripts/lib/graffiti.mjs`.

## Run locally

Needs Node.js 22 or newer and Docker. The web checks below were run; the Docker and dev server steps were not run in the last review.

```bash
cp .env.example .env
npm ci
docker compose up -d got-db
set -a; . ./.env; set +a
npm run dev
```

Open http://localhost:3000. Checks:

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

`npm test` last passed with 160 web tests and 24 shared tests.

The iOS app needs Xcode 26 (deployment target iOS 26.2). Device setup is in [`apps/ios/CLAUDE.md`](apps/ios/CLAUDE.md). The iOS and AR code has not been run or tested outside the original device builds.

## Status

The hosted demo is no longer running. This is a weekend project, so expect rough edges.

## Layout

```text
apps/web/          Web app, API, map, dashboard
apps/ios/          Native AR client
packages/shared/   TypeScript API contract
db/                PostgreSQL schema
scripts/           Tests, seeding, graffiti tools
docs/              Product, judging, demo, operations
```

See the [Devpost draft](docs/devpost-final-draft.md), [judging criteria](docs/judging-criteria.md), [demo runbook](docs/DEMO-RUNBOOK.md) and [ops notes](docs/OPS.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), the [Code of Conduct](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).

## License

No license has been chosen yet, so all rights are reserved for now.

## Credits

Built by Alaqmar Gandhi and Connor Bernard. Connor made the pitch deck, the Devpost and judging docs, the app icons and the first Reve sticker bundle.
