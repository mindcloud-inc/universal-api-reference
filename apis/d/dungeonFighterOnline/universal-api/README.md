# <img src="https://images.mindcloud.co/apps/icons/favicon-16x16_1776269556293.png" alt="Dungeon Fighter Online logo" width="28" height="28"> Dungeon Fighter Online: Universal API

Dungeon Fighter Online is a multiplayer action RPG. This MindCloud app wraps Neople Developers' Dungeon & Fighter Open API for read-only game metadata such as server, character, auction, item, and job information.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dungeonFighterOnline/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dfoneople.com/
- **Vendor API docs:** https://developers.neople.co.kr/contents/apiDocs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Servers](actions/list-servers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/list-servers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Auction Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auction Item](actions/get-auction-item.md) | read | Retrieves an auction listing from Dungeon Fighter Online. |
| [Search Auction Items](actions/search-auction-items.md) | read | Finds auction listings in Dungeon Fighter Online by item name. |

### Avatar Market Hashtag

| Action | Operation | Description |
| --- | --- | --- |
| [List Avatar Market Hashtags](actions/list-avatar-market-hashtags.md) | read | Retrieves avatar market hashtags from Dungeon Fighter Online. |

### Avatar Market Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Get Avatar Market Sale](actions/get-avatar-market-sale.md) | read | Retrieves an avatar market listing from Dungeon Fighter Online. |
| [Search Avatar Market Sales](actions/search-avatar-market-sales.md) | read | Finds avatar market listings in Dungeon Fighter Online. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves item details from Dungeon Fighter Online. |
| [Get Multiple Items](actions/get-multiple-items.md) | read | Retrieves details for multiple items from Dungeon Fighter Online. |
| [Search Items](actions/search-items.md) | read | Finds items in Dungeon Fighter Online by item name. |

### Item Hashtag

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Hashtags](actions/list-item-hashtags.md) | read | Retrieves item hashtags from Dungeon Fighter Online. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Jobs](actions/list-jobs.md) | read | Retrieves job information from Dungeon Fighter Online. |

### Server

| Action | Operation | Description |
| --- | --- | --- |
| [List Servers](actions/list-servers.md) | read | Retrieves server information from Dungeon Fighter Online. |

### Set Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Multiple Set Items](actions/get-multiple-set-items.md) | read | Retrieves details for multiple set items from Dungeon Fighter Online. |
| [Get Set Item](actions/get-set-item.md) | read | Retrieves set item details from Dungeon Fighter Online. |
| [Search Set Items](actions/search-set-items.md) | read | Finds set items in Dungeon Fighter Online by set name. |

### Skill

| Action | Operation | Description |
| --- | --- | --- |
| [Get Multiple Skills](actions/get-multiple-skills.md) | read | Retrieves details for multiple skills from Dungeon Fighter Online. |
| [Get Skill](actions/get-skill.md) | read | Retrieves skill details from Dungeon Fighter Online. |
| [List Skills](actions/list-skills.md) | read | Retrieves a job's skills from Dungeon Fighter Online. |

### Sold Auction Item

| Action | Operation | Description |
| --- | --- | --- |
| [Search Sold Auction Items](actions/search-sold-auction-items.md) | read | Finds sold auction listings in Dungeon Fighter Online by item name. |

### Sold Avatar Market Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Avatar Market Sold Item](actions/get-avatar-market-sold-item.md) | read | Retrieves sold avatar market pricing from Dungeon Fighter Online. |
| [Search Avatar Market Sold Items](actions/search-avatar-market-sold-items.md) | read | Finds sold avatar market listings in Dungeon Fighter Online. |

