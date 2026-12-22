# Fluxguard: Get Page Data

Retrieves data for a monitored page from Fluxguard.

```
POST https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/get-page-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fluxguard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/get-page-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "string",
    "sessionId": "string",
    "pageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/get-page-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": "string",
      "sessionId": "string",
      "pageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteId` | string | yes |  |
| `sessionId` | string | yes |  |
| `pageId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "orgId": "string",
      "pageCategories": [
        {}
      ],
      "path": "string",
      "session": {},
      "site": {},
      "siteCategories": [
        {}
      ],
      "status": "string",
      "url": "https://example.com",
      "versions": 1,
      "versionsKept": 1,
      "viewUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `id` | string |  |
| `orgId` | string |  |
| `pageCategories` | array<object> |  |
| `path` | string |  |
| `session` | object |  |
| `site` | object |  |
| `siteCategories` | array<object> |  |
| `status` | string |  |
| `url` | string |  |
| `versions` | number |  |
| `versionsKept` | number |  |
| `viewUrl` | string |  |

## Native endpoint

Through the native Fluxguard API, this operation is `GET /site/:siteId/session/:sessionId/page/:pageId` (base URL `https://api.fluxguard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page-data.md) for the provider-specific parameters and requirements.

