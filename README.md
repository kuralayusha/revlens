<p align="center">
  <a href="https://revlens.yusha.dev"><img src="assets/banner.jpg" alt="Revlens: spot a car, own the card" width="100%"></a>
</p>

<h3 align="center">Spot a car. Own the card.</h3>

<p align="center">
Point your phone at a car and turn it into a collectible: identified by AI, drawn as poster art,<br>
rated by rarity and parked in your garage.
</p>

<p align="center">
  <a href="https://revlens.yusha.dev"><b>revlens.yusha.dev</b></a> · Coming soon to the App Store · <a href="https://revlens.yusha.dev">Join the waitlist</a>
</p>

> This is a **showcase repository**. Revlens is a closed-source product, so no application code is published here.

## Screens

<p align="center">
  <img src="assets/scan.jpg" width="24%" alt="Scan it, collect it">
  <img src="assets/garage.jpg" width="24%" alt="Your garage">
  <img src="assets/specs.jpg" width="24%" alt="Specs for every car">
  <img src="assets/rarity.jpg" width="24%" alt="Rarity tiers">
</p>
<p align="center">
  <img src="assets/market.jpg" width="24%" alt="Player market">
  <img src="assets/leaderboard.jpg" width="24%" alt="Garage leaderboard">
  <img src="assets/sell.jpg" width="24%" alt="Set your own price">
</p>

<sub>Screens show demo data. Card artwork is AI-generated from sample photos; see the <a href="https://revlens.yusha.dev/en/credits">photo credits and licences</a>.</sub>

## What you can do

- **Scan** a car you meet in the street and get a card with make, model, generation, estimated specs and game stats
- **Collect** them in your garage, across five rarity tiers from Common to Legendary
- **Discover**: the first eligible player to find a model gets credit for it
- **Trade** with other players on the market, or quick-sell
- **Compete** on garage value and discovery leaderboards

Available in English, German and Turkish.

## How a scan works

```mermaid
flowchart TD
    A[Photo from the phone camera] --> B[Resize and strip EXIF / location]
    B --> C[AI vision: which car, and where are plates and faces]
    C --> D[Server blurs plates and faces]
    D --> E[Match against the vehicle reference catalogue]
    E --> F[Trust check: real, sharp, not a duplicate]
    F --> G[Rules engine: stats, rarity, coin value]
    D --> H[AI poster artwork from the blurred photo]
    G --> I[Collectible card in your garage]
    H --> I
```

If the model is unsure, or there are several cars in the frame, the app asks "Is this the one?" instead of guessing. Once the artwork exists, the original photo is deleted.

## Data

| Reference catalogue (initial build) | |
|---|---|
| Makes covered by the curated seed | 73 |
| Model families | 350 |
| Generations | 895 |
| Special variants | 528 |
| Name aliases used for matching | 14,000+ |

Sources: [US EPA / DOE fueleconomy.gov](https://www.fueleconomy.gov) and [NHTSA vPIC](https://vpic.nhtsa.dot.gov/api/) for identity, [Wikidata](https://www.wikidata.org) (CC0) for selected measurements, and model-generated estimates for the gaps.

Values and many specs are **estimates for a game**, not market prices or measured facts. The app tags information by where it came from, so a guess never looks like a fact.

## The algorithms, in short

- **Name resolution:** the model's answer is mapped through make, model, generation and variant aliases to one catalogue entry. Unknown cars are queued for review rather than invented on the spot.
- **Layered values:** the most specific data wins (variant, then generation, then family), and every field keeps its provenance.
- **Plausibility checks:** estimated figures are tested against simple physics relations (power, weight, acceleration, top speed), and outliers are flagged for review.
- **Deterministic game layer:** a seeded generator keyed to the catalogue entry gives the same car the same stats; real figures drive them, with only a small bounded variation.
- **Rarity and economy:** a car's estimated value is compressed by a power curve into coins, and coins decide its tier. The market has fees and price bounds, tested with economy simulations.
- **Anti-cheat:** perceptual hashing catches re-used photos, and each scan gets a trust level that decides which rewards it can earn.

## Under the hood

TypeScript end to end · Expo / React Native (iOS first) · Fastify · SQLite · a durable job queue for the AI steps · shared schema contracts between app and server · automated unit, API and end-to-end tests.

---

<sub>© Revlens. All rights reserved. Screenshots, artwork and text may not be reused without permission.</sub>

## License

© 2026 Yusha Kuralay. [All rights reserved](LICENSE).
