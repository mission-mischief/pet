# pet

Standalone data repo for [Mission Mischief](https://missionmischief.online) — a community discovery game that sends players on real-world missions at real nearby locations.

Covers PetSmart, Petco, and Pet Supplies Plus across the US.

**Live data:** https://mission-mischief.github.io/pet/data/pet.json

**Records:** <!-- RECORD_COUNT_START -->3085<!-- RECORD_COUNT_END -->

---

## Schema

```json
{
  "id": "pet_tx_austin_petsmart_a1b2c3",
  "name": "PetSmart",
  "brand": "PetSmart",
  "type": "pet",
  "subtype": "pet_store",
  "address": "123 Main St",
  "city": "Austin",
  "state": "TX",
  "zip": "78701",
  "lat": 30.2672,
  "lng": -97.7431,
  "phone": "+15125551234",
  "website": "https://www.petsmart.com/...",
  "hasEvents": false,
  "overtureId": "abc123-...",
  "lastUpdated": "2025-01-06"
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | string | `pet_{state}_{city}_{brand}_{suffix}` |
| `name` | string | |
| `brand` | string | Chain brand name |
| `type` | string | Always `pet` |
| `subtype` | string | Always `pet_store` |
| `address` | string\|null | |
| `city` | string\|null | |
| `state` | string\|null | |
| `zip` | string\|null | |
| `lat` | number | |
| `lng` | number | |
| `phone` | string\|null | |
| `website` | string\|null | |
| `hasEvents` | boolean | Always `false` |
| `overtureId` | string\|null | Overture Maps place ID |
| `lastUpdated` | string | ISO date |

> Future fields to consider: `verified`, `active`, `flagged`, `flagCount`, `ratingAvg`, `ratingCount` — for moderation and user ratings once that system is built.

---

## Brands

| Subtype | Brands |
|---|---|
| `pet_store` | PetSmart, Petco, Pet Supplies Plus |

---

## Refresh schedule

GitHub Action runs quarterly. Validates ≥ 2,500 records before committing.

---

## Data source

Location data sourced from the **Overture Maps Foundation Places dataset** via **AWS Athena**.

> Overture Maps Foundation — [CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/)

---

## License

MIT © 2026 Loyal9 LLC
