# <img src="https://images.mindcloud.co/apps/icons/fun-translations_1785426493942.png" alt="Fun Translations logo" width="28" height="28"> Fun Translations: Universal API

Fun Translations through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/funTranslations/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Translate to Dothraki](actions/translate-dothraki.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/funTranslations/actions/translate-dothraki/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

## Actions (6)

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Translate to Dothraki](actions/translate-dothraki.md) | read |  |
| [Translate to Klingon](actions/translate-klingon.md) | read |  |
| [Translate to Minion](actions/translate-minion.md) | read |  |
| [Translate to Pirate](actions/translate-pirate.md) | read |  |
| [Translate to Shakespeare](actions/translate-shakespeare.md) | read |  |
| [Translate to Yoda](actions/translate-yoda.md) | read |  |

