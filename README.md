# missionmischief-pet

Pet store location data for [Mission Mischief](https://github.com/mission-mischief) — covering PetSmart, Petco, and Pet Supplies Plus across the US. Powers in-game missions that connect players to local pet stores and animal shelters.

Served as a static JSON feed via GitHub Pages:
```
https://mission-mischief.github.io/missionmischief-pet/data/pet.json
```

## Data Source

Location data sourced from the [Overture Maps Foundation](https://overturemaps.org/) Places dataset, queried via AWS Athena.

> Overture Maps data is made available under the [CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/) license.

## Usage

```bash
npm install
npm run fetch
```

Requires AWS credentials and an Athena output bucket set via environment variables (see `.env`).

## License

MIT © 2026 [Loyal9 LLC](https://loyal9.com)
