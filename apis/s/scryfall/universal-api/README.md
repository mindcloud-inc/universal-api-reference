# <img src="https://images.mindcloud.co/apps/icons/icon_1746488898626.png" alt="Scryfall logo" width="28" height="28"> Scryfall: Universal API

Scryfall provides a public API for Magic: The Gathering card search, card details, sets, rulings, symbols, catalogs, and bulk data metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scryfall/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scryfall.com
- **Vendor API docs:** https://scryfall.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sets](actions/list-sets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/list-sets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Artifact Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Artifact Types](actions/list-artifact-types.md) | read | Retrieves the artifact type catalog from Scryfall. |

### Artist Name

| Action | Operation | Description |
| --- | --- | --- |
| [List Artist Names](actions/list-artist-names.md) | read | Retrieves the artist name catalog from Scryfall. |

### Bulk Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Data](actions/get-bulk-data.md) | read | Retrieves a bulk data record from Scryfall by type. |
| [List Bulk Data](actions/list-bulk-data.md) | read | Retrieves bulk data records from Scryfall. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card By Arena ID](actions/get-card-by-arena-id.md) | read | Retrieves a card from Scryfall by Arena ID. |
| [Get Card By MTGO ID](actions/get-card-by-mtgo-id.md) | read | Retrieves a card from Scryfall by MTGO ID. |
| [Get Card By Multiverse ID](actions/get-card-by-multiverse-id.md) | read | Retrieves a card from Scryfall by Multiverse ID. |
| [Get Card By Name](actions/get-card-by-name.md) | read | Retrieves a card from Scryfall by name. |
| [Get Card By Scryfall ID](actions/get-card-by-scryfall-id.md) | read | Retrieves a card from Scryfall by Scryfall ID. |
| [Get Card By Set And Number](actions/get-card-by-set-and-number.md) | read | Retrieves a card from Scryfall by set and collector number. |
| [Get Random Card](actions/get-random-card.md) | read | Retrieves a random card from Scryfall. |
| [Search Cards](actions/search-cards.md) | read | Finds cards in Scryfall by search query. |

### Card Name

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Card Names](actions/autocomplete-card-names.md) | read | Finds card names in Scryfall by fuzzy text match. |
| [List Card Names](actions/list-card-names.md) | read | Retrieves the card name catalog from Scryfall. |

### Card Symbol

| Action | Operation | Description |
| --- | --- | --- |
| [List Card Symbols](actions/list-card-symbols.md) | read | Retrieves card symbols from Scryfall. |

### Creature Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Creature Types](actions/list-creature-types.md) | read | Retrieves the creature type catalog from Scryfall. |

### Enchantment Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Enchantment Types](actions/list-enchantment-types.md) | read | Retrieves the enchantment type catalog from Scryfall. |

### Keyword Ability

| Action | Operation | Description |
| --- | --- | --- |
| [List Keyword Abilities](actions/list-keyword-abilities.md) | read | Retrieves the keyword ability catalog from Scryfall. |

### Land Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Land Types](actions/list-land-types.md) | read | Retrieves the land type catalog from Scryfall. |

### Planeswalker Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Planeswalker Types](actions/list-planeswalker-types.md) | read | Retrieves the planeswalker type catalog from Scryfall. |

### Power

| Action | Operation | Description |
| --- | --- | --- |
| [List Powers](actions/list-powers.md) | read | Retrieves the power value catalog from Scryfall. |

### Ruling

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card Rulings](actions/get-card-rulings.md) | read | Retrieves card rulings from Scryfall by Scryfall ID. |
| [Get MTGO Card Rulings](actions/get-mtgo-card-rulings.md) | read | Retrieves card rulings from Scryfall by MTGO ID. |
| [Get Multiverse Card Rulings](actions/get-multiverse-card-rulings.md) | read | Retrieves card rulings from Scryfall by Multiverse ID. |

### Set

| Action | Operation | Description |
| --- | --- | --- |
| [Get Set](actions/get-set.md) | read | Retrieves a card set from Scryfall by code. |
| [List Sets](actions/list-sets.md) | read | Retrieves all card sets from Scryfall. |

### Spell Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Spell Types](actions/list-spell-types.md) | read | Retrieves the spell type catalog from Scryfall. |

### Toughness

| Action | Operation | Description |
| --- | --- | --- |
| [List Toughnesses](actions/list-toughnesses.md) | read | Retrieves the toughness value catalog from Scryfall. |

### Watermark

| Action | Operation | Description |
| --- | --- | --- |
| [List Watermarks](actions/list-watermarks.md) | read | Retrieves the watermark catalog from Scryfall. |

### Word

| Action | Operation | Description |
| --- | --- | --- |
| [List Word Bank](actions/list-word-bank.md) | read | Retrieves the word bank catalog from Scryfall. |

