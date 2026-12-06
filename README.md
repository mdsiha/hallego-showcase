<p align="center"><img src="docs/img/logo.png" width="240" alt="Hallego"></p>

# Hallego, architecture showcase

Hallego is a hyperlocal second-hand marketplace for families with children, live on Google Play in Turkey. I designed and built the whole product on my own: API, mobile app, website, admin panel, infrastructure and AI moderation.

The source code is private because it is a product in production. This repository shows how it is built, with the numbers and a selection of the architecture decision records (ADRs).

Version française : [README.fr.md](./README.fr.md)

## Links

- App: [Hallego on Google Play](https://play.google.com/store/apps/details?id=com.hallego.app)
- Website: [hallego.com](https://hallego.com)
- Open source package I extracted from the project: [@mdsiha369/adonis-mercure](https://www.npmjs.com/package/@mdsiha369/adonis-mercure) ([source](https://github.com/mdsiha/adonis-mercure))
- Live demo of my earlier project Kaybaz (no account needed): [kaybaz.md-x.dev](https://kaybaz.md-x.dev)

## System overview

```mermaid
flowchart LR
  M[Flutter app<br/>Android] -->|REST| A[AdonisJS API<br/>TypeScript]
  W[Next.js website] -->|REST| A
  X[Next.js admin panel<br/>behind Cloudflare Access] -->|REST| A
  A --> P[(PostgreSQL + PostGIS)]
  A --> R[(Redis)]
  R --> Q[BullMQ workers]
  Q --> AI[Vision LLM<br/>moderation by flags]
  A -->|publish| H[Mercure hub<br/>SSE]
  H -->|real-time messages| M
```

## By the numbers

Measured on the code base on 2026-12-06.

| Part                   | Figure                                             |
| ---------------------- | -------------------------------------------------- |
| API                    | 30 modules, 200 endpoints, 126 database migrations |
| Mobile app             | 60 screens, 45 BLoCs (Flutter)                     |
| Automated tests        | 1,472 API, 1,186 Flutter, 34 website, all passing  |
| Architecture decisions | 28 ADRs, 5 published here                          |

## Stack

- **API**: Node.js 22, AdonisJS 6, TypeScript, PostgreSQL 17 with PostGIS, Redis, BullMQ
- **Mobile**: Flutter, BLoC
- **Web**: Next.js 16, React 19, Tailwind CSS, in a pnpm monorepo (public site and admin panel)
- **Real time**: Mercure over Server-Sent Events
- **AI**: Anthropic Claude behind a provider abstraction (OpenAI is supported)
- **Infrastructure**: Docker, Coolify on Hetzner, GitHub Actions, Cloudflare

## The app

<p>
<img src="docs/img/01_home.jpg" width="30%" alt="Home"> <img src="docs/img/03_filters.jpg" width="30%" alt="Filters"> <img src="docs/img/04_results.jpg" width="30%" alt="Search results">
</p>

The interface is in Turkish.

## Things worth a look

**AI-assisted moderation.** Every new ad goes through an asynchronous pipeline. A vision model analyses the photos and reports specific problems as flags: no flag publishes the ad, a serious flag sends it back to its author, a light flag sends it to a human moderator, and any model failure ends in human review. The pipeline has an automatic kill switch when the model fails, versioned prompts, a benchmark corpus to compare prompt versions, and an admin console that tracks cost, latency and quality.

**Real-time messaging.** Chat uses Mercure (SSE) rather than WebSockets, with token-scoped private topics. See [ADR-0002](./docs/adr/0002-mercure-sse-over-websockets.md). The adapter I wrote for AdonisJS is published on npm.

**Clean backend structure.** Each business module follows an Action, Controller, Repository layout so that controllers stay thin. See [ADR-0005](./docs/adr/0005-action-controller-repository.md).

**Pragmatic infrastructure choices.** PostgreSQL full-text search instead of Elasticsearch ([ADR-0003](./docs/adr/0003-postgresql-fts-over-elasticsearch.md)), and Redis with BullMQ instead of a cloud queue ([ADR-0004](./docs/adr/0004-bullmq-redis-over-cloud-queues.md)).

**Privacy by design.** The product follows the Turkish data protection law (KVKK): encryption at rest, audit logs, soft deletes, and server-side obfuscation of exact locations.

<p><img src="docs/img/06_location.jpg" width="40%" alt="Approximate ad location on a map"><br><sub>The exact address is never shown: the app displays a 750 m circle computed on the server.</sub></p>

## Kaybaz, a live demo you can try

Kaybaz is the Turkish marketplace I built alone from 2018. It ran in production until 2022, and in 2026 I put it back online as a public demo. Hallego is my current product, Kaybaz shows an earlier one and how I make an old system safe to expose. The source code is private. The interface is in Turkish, the demo banner is in English.

**Try it in two minutes, without an account.** Open [kaybaz.md-x.dev](https://kaybaz.md-x.dev), go to the sign-in page, click "Try as buyer", open a listing and buy it. The payment is simulated and no real money moves: the funds stay in escrow until you confirm the reception. Then sign out and click "Try as seller" to see the order from the other side. "Try as admin" opens the back office in read-only mode.

**What it demonstrates.** An escrow payment flow with scheduled automatic refunds, shipping with returns and disputes, real-time chat with Socket.IO, location search over four levels of Turkish administrative data with a Leaflet map, and an installable PWA. Kaybaz stack: AdonisJS 5, Vue 3 with Quasar, PostgreSQL 17, Docker, Coolify on Hetzner, Cloudflare. About 55,000 lines of code.

**Making a public demo safe.** One `DEMO_MODE` switch turns every outgoing integration into a local simulation: payment gateway, invoicing, e-mail. Registration is closed and the demo accounts are locked: no password change, no listing changes, no file upload. The data is anonymised and the photos carry no EXIF metadata. A script restores a clean copy of the database every night by building a new database next to the live one, checking it, then swapping the names, so a failed reset leaves the demo untouched.

## Published decision records

| ADR                                                          | Decision                                       |
| ------------------------------------------------------------ | ---------------------------------------------- |
| [0001](./docs/adr/0001-adonisjs-v6-over-nestjs.md)           | AdonisJS 6 over NestJS                         |
| [0002](./docs/adr/0002-mercure-sse-over-websockets.md)       | Mercure and SSE over WebSockets                |
| [0003](./docs/adr/0003-postgresql-fts-over-elasticsearch.md) | PostgreSQL full-text search over Elasticsearch |
| [0004](./docs/adr/0004-bullmq-redis-over-cloud-queues.md)    | BullMQ and Redis over cloud queues             |
| [0005](./docs/adr/0005-action-controller-repository.md)      | Action, Controller, Repository pattern         |

The other ADRs cover security and operations details and stay private.

## Contact

Michael DAS, full-stack software developer, relocating to Ottawa, Canada.

&copy; 2026 Michael DAS. All rights reserved. The text and images in this repository are shared for presentation purposes only.
