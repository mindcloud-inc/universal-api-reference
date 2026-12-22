# InsightIQ: Fetch Public Creator Content

Retrieves public creator content from InsightIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/fetch-public-creator-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InsightIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/fetch-public-creator-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileUrl": "https://example.com",
    "workPlatformId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/fetch-public-creator-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileUrl": "https://example.com",
      "workPlatformId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contentType` | string | no | Content type filter for profile content fetches Default: `REELS`. |
| `offset` | number | no | Sequential offset for profile content pagination Default: `0`. |
| `profileUrl` | string | yes | Public profile URL to fetch content from |
| `workPlatformId` | string | yes | Work platform ID for the profile |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "metadata": {},
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `metadata` | object |  |
| `updated_at` | date |  |

## Native endpoint

Through the native InsightIQ API, this operation is `POST /v1/social/creators/contents/fetch` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-public-creator-content.md) for the provider-specific parameters and requirements.

