# Dealfront: Download Feed Report

Retrieves a feed report from Dealfront.

```
POST https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/download-feed-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dealfront `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/download-feed-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "downloadFileName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/download-feed-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "downloadFileName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `downloadFileName` | string | yes | File name portion from the download_url returned by the export status response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "keywords": [
          "string"
        ],
        "quality": 1,
        "stats": {
          "bounces": 1,
          "lastVisit": "2026-05-07T12:00:00.000Z",
          "pageviews": 1,
          "visits": 1
        }
      },
      "id": "string",
      "relationships": {
        "lead": {
          "data": {
            "id": "string",
            "type": "string"
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.keywords[]` | string |  |
| `attributes.quality` | number |  |
| `attributes.stats.bounces` | number |  |
| `attributes.stats.lastVisit` | date |  |
| `attributes.stats.pageviews` | number |  |
| `attributes.stats.visits` | number |  |
| `id` | string |  |
| `relationships.lead.data.id` | string |  |
| `relationships.lead.data.type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Dealfront API, this operation is `GET /download/:download_file_name` (base URL `https://api.leadfeeder.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-feed-report.md) for the provider-specific parameters and requirements.

