# Lasso X: List Paqle News

Retrieves Paqle news for a Lasso X entity.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-paqle-news/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-paqle-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lasso_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-paqle-news/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lasso_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lasso_id` | string | yes | Lasso ID, for example CVR-1-34580820. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "continuationToken": "string",
      "news": [
        {
          "content": "string",
          "headline": "string",
          "lassoIds": [
            "string"
          ],
          "promotedUntil": "2026-05-07T12:00:00.000Z",
          "provider": "string",
          "providerData": {
            "extract": [
              {
                "text": "string"
              }
            ],
            "headline": [
              {
                "text": "string"
              }
            ],
            "paqleUrl": "https://example.com",
            "published": "2026-05-07T12:00:00.000Z",
            "sourceName": "Ava Chen",
            "url": "https://example.com"
          },
          "storyId": "string",
          "time": "2026-05-07T12:00:00.000Z",
          "type": "string",
          "uniqueId": "string",
          "url": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `continuationToken` | string |  |
| `news[].content` | string |  |
| `news[].headline` | string |  |
| `news[].lassoIds[]` | string |  |
| `news[].promotedUntil` | date |  |
| `news[].provider` | string |  |
| `news[].providerData.extract[].text` | string |  |
| `news[].providerData.headline[].text` | string |  |
| `news[].providerData.paqleUrl` | string |  |
| `news[].providerData.published` | date |  |
| `news[].providerData.sourceName` | string |  |
| `news[].providerData.url` | string |  |
| `news[].storyId` | string |  |
| `news[].time` | date |  |
| `news[].type` | string |  |
| `news[].uniqueId` | string |  |
| `news[].url` | string |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /data/paqle/:lassoId/news` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-paqle-news.md) for the provider-specific parameters and requirements.

