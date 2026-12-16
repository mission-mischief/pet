# missionmischief-pet — Repo Roadmap & Handoff Notes

## What This Repo Is

Brand location data for Mission Mischief — pet stores.
PetSmart, Petco, Pet Supplies Plus.
Connects to shelter missions — players already going to shelters,
now they can also hit pet stores for supplies to bring.
Pulls from Overture Maps Places via AWS Athena. Serves via GitHub Pages.

Fetch URL:
```
https://mission-mischief.github.io/missionmischief-pet/data/pet.json
```

---

## Brands Covered

| Brand | Notes |
|---|---|
| PetSmart | Largest coverage nationally |
| Petco | Strong national coverage |
| Pet Supplies Plus | Midwest + Southeast heavy |

---

## Missions That Use This Data

- M39 — Cat Fishing: Fish with cat toy as bait (buy toy at pet store first)
- M40 — Cat Shelter: Take cat toy to animal shelter

New missions unlocked by this data:
- Pet store mission — ask employee which toy the cats prefer, test 3 of them
- Buy the weirdest named pet food, read ingredients out loud to a stranger

Confession templates:
```
M39: #iboughtacattoyat[LOCATION]andwentfishingwithit
M40: #iboughtacattoyat[LOCATION]anddonatedittoashelterlikeahero
```

---

## Data Source

Overture Maps Places Dataset — same Athena setup as missionmischief-coffee.
See missionmischief-coffee ROADMAP.md for full Athena setup instructions.

---

## Repo Structure

```
missionmischief-pet/
├── data/
│   └── pet.json
├── scripts/
│   └── fetch-pet.js
├── .github/
│   └── workflows/
│       └── refresh.yml
└── ROADMAP.md
```

---

## The Athena Query

```sql
SELECT
  id,
  names.primary AS name,
  brand.name AS brand,
  categories.primary AS category,
  addresses.list[1].element.freeform AS address,
  addresses.list[1].element.locality AS city,
  addresses.list[1].element.region AS state,
  addresses.list[1].element.postcode AS zip,
  ST_X(ST_GeomFromBinary(geometry)) AS lng,
  ST_Y(ST_GeomFromBinary(geometry)) AS lat,
  websites.list[1].element AS website,
  phones.list[1].element AS phone
FROM overture.release__2025_01_22.place
WHERE addresses.list[1].element.country = 'US'
AND brand.name IN (
  'PetSmart',
  'Petco',
  'Pet Supplies Plus'
)
```

---

## Output Schema

```json
{
  "id": "pet_ca_riverside_petsmart_001",
  "name": "PetSmart",
  "brand": "PetSmart",
  "type": "pet",
  "subtype": "pet_store",
  "address": "3680 Tyler St",
  "city": "Riverside",
  "state": "CA",
  "zip": "92503",
  "lat": 33.9521,
  "lng": -117.4102,
  "website": "https://www.petsmart.com",
  "phone": "(951) 555-0177",
  "verified": false,
  "active": true,
  "flagged": false,
  "flagCount": 0,
  "ratingAvg": null,
  "ratingCount": 0,
  "overtureId": "08f2a100...",
  "lastUpdated": "2025-01-01"
}
```

---

## GitHub Action — .github/workflows/refresh.yml

```yaml
name: Refresh Pet Data

on:
  schedule:
    - cron: '0 6 1 */3 *'   # Quarterly — offset 4hrs from coffee repo
  workflow_dispatch:

jobs:
  refresh:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - name: Install dependencies
        run: npm install
      - name: Fetch pet locations from Overture
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          AWS_DEFAULT_REGION: us-east-1
          ATHENA_OUTPUT_BUCKET: ${{ secrets.ATHENA_OUTPUT_BUCKET }}
        run: node scripts/fetch-pet.js
      - name: Commit updated data
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add data/pet.json
          git diff --staged --quiet || git commit -m "chore: refresh pet data $(date -u +%Y-%m-%d)"
          git push
```

---

## package.json

```json
{
  "name": "missionmischief-pet",
  "version": "1.0.0",
  "type": "module",
  "scripts": { "fetch": "node scripts/fetch-pet.js" },
  "dependencies": {
    "@aws-sdk/client-athena": "^3.0.0",
    "@aws-sdk/client-s3": "^3.0.0"
  }
}
```

---

## First Run Checklist

- [ ] Athena connection already set up (shared from coffee repo)
- [ ] Create repo under mission-mischief org
- [ ] Enable GitHub Pages + `.nojekyll` + `_config.yml`
- [ ] `npm install` + `npm run fetch` locally
- [ ] Commit and push `data/pet.json`
- [ ] Add GitHub Action
- [ ] Confirm live at GitHub Pages URL

---

## Status
- [ ] Repo created
- [ ] Initial data seeded
- [ ] GitHub Action running
- [ ] GitHub Pages live
