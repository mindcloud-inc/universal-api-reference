# <img src="https://images.mindcloud.co/apps/icons/freepik_1776266882952.png" alt="Freepik logo" width="28" height="28"> Freepik: Universal API

Search, retrieve, download, and generate creative assets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/freepik/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.freepik.com/
- **Vendor API docs:** https://docs.freepik.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Resources](actions/search-resources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freepik/actions/search-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Icon

| Action | Operation | Description |
| --- | --- | --- |
| [Get Icon](actions/get-icon.md) | read | Retrieves detailed icon information from Freepik. |
| [Search Icons](actions/search-icons.md) | read | Finds Freepik icons by search term and filters. |

### Icon Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Icon](actions/download-icon.md) | read | Retrieves a Freepik icon download URL. |

### Lora

| Action | Operation | Description |
| --- | --- | --- |
| [List LoRAs](actions/list-loras.md) | read |  |

### Music Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Music](actions/download-music.md) | read | Retrieves a Freepik music download URL. |

### Music Track

| Action | Operation | Description |
| --- | --- | --- |
| [Get Music](actions/get-music.md) | read | Retrieves detailed music information from Freepik. |
| [Search Music](actions/search-music.md) | read | Finds Freepik music by search term and filters. |

### Prompt Improvement Task

| Action | Operation | Description |
| --- | --- | --- |
| [Improve Prompt](actions/improve-prompt.md) | create |  |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource](actions/get-resource.md) | read | Retrieves detailed resource information from Freepik. |
| [Search Resources](actions/search-resources.md) | read | Finds Freepik resources by search term and filters. |

### Resource Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Resource](actions/download-resource.md) | read | Retrieves a Freepik resource download URL. |

### Resource Download Format

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Download Format](actions/get-resource-download-format.md) | read | Retrieves a Freepik resource download in a specified format. |

### Sound Effect

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sound Effect](actions/get-sound-effect.md) | read |  |
| [Search Sound Effects](actions/search-sound-effects.md) | read |  |

### Sound Effect Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Sound Effect](actions/download-sound-effect.md) | read |  |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video](actions/get-video.md) | read | Retrieves detailed video information from Freepik. |
| [Search Videos](actions/search-videos.md) | read | Finds Freepik videos by search term and filters. |

### Workflow App

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow App](actions/get-workflow-app.md) | read |  |
| [List My Workflow Apps](actions/list-my-workflow-apps.md) | read |  |
| [List Workflow Apps](actions/list-workflow-apps.md) | read |  |

