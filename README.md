# open.football.championship

A deterministic football championship monorepo — Rust + pnpm/Turborepo with one pure Rust engine, one WebAssembly package, one shared static Next.js site, and one canonical Python data pipeline.

The umbrella product contains six championship collections:

- **FIFA Open World Cup** — all 211 FIFA member associations in regional preliminaries, a seeded 128-team bracket, Monte Carlo analysis, and an 11-division federation league pyramid.
- **American Championship** — all 51 CONCACAF and CONMEBOL member associations, including six clearly marked estimated non-FIFA CONCACAF associations.
- **Asian Championship** — the 11 ASEAN associations, 46 FIFA-ranked AFC associations, the 20-team East Asia + ASEAN set, and the 47-team AFC conference set including unranked Northern Mariana Islands.
- **CAF Championship** — all 54 officially FIFA-ranked CAF member associations in a seeded knockout cup and a three-division league with direct three-up/three-down seasonal movement.
- **OFC Championship** — all 13 OFC member associations in a seeded knockout cup and a one-division round-robin league, with Tuvalu and Kiribati clearly marked as estimated non-FIFA entries.
- **Europe** — European club formats derived from Opta league and club power ratings, plus all 55 UEFA member associations in a seeded international knockout cup and a 20/20/15 three-division league with direct three-up/three-down seasonal movement.

## Screenshots

![UEFA league simulator in action](assets/demo/uefa-league-demo.gif)

| Simulation hub | UEFA league table |
| --- | --- |
| ![Championship simulation hub](assets/demo/simulation-hub.png) | ![UEFA league simulator](assets/demo/uefa-league.png) |
| **Division league season** | **Division knockout playoff** |
| ![Three-division league table](assets/demo/division-3-A-league.png) | ![Promotion and relegation knockout](assets/demo/division-3-A-knockout.png) |

## Routes

- `/simulation` — umbrella hub
- `/simulation/fifa` — FIFA Open World Cup formats
  - `/simulation/fifa/seed`
  - `/simulation/fifa/monte-carlo`
  - `/simulation/fifa/divisions`
- `/simulation/american` — American formats
  - `/simulation/american/league/division-3`
  - `/simulation/american/league/division-4`
  - `/simulation/american/cup`
- `/simulation/african` — CAF formats
  - `/simulation/african/cup`
  - `/simulation/african/league`
- `/simulation/oceania` — OFC formats
  - `/simulation/oceania/cup`
  - `/simulation/oceania/league`
- `/simulation/asian` — Asian formats
  - `/simulation/asian/league/{all,tier,top8}`
  - `/simulation/asian/cup/{single,double,league}`
  - `/simulation/asian/east-asia/{league,tier,cup}`
  - `/simulation/asian/conferences/east-west/{1,2,3,4}-division`
  - `/simulation/asian/conferences/east-west-south-central/{1,2}-division`
  - `/simulation/asian/conferences/east-west-south-central/cup`
- `/simulation/europe` — European club and UEFA international formats
  - `/simulation/europe/clubs/swiss/{full,knockout}`
  - `/simulation/europe/clubs/league/{single,double}`
  - `/simulation/europe/clubs/cup/{single,double}`
  - `/simulation/europe/international/{cup,league}`
- `/blog` — engineering notes and announcements

## License

MIT
