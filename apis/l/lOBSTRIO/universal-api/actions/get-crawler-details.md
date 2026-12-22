# LOBSTR.IO: Get Crawler Details

Retrieves crawler details from LOBSTR.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-crawler-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LOBSTR.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-crawler-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "crawlerHash": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-crawler-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "crawlerHash": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `crawlerHash` | string | yes | The unique identifier (hash) of the crawler. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": {},
      "creditsPerEmail": {},
      "creditsPerRow": {},
      "defaultWorkerStats": {},
      "description": "string",
      "emailWorkerStats": {},
      "hasEmailVerification": true,
      "hasIssues": true,
      "icon": "string",
      "id": "string",
      "input": [
        {}
      ],
      "isAvailable": true,
      "isPremium": true,
      "isPublic": true,
      "maxConcurrency": 1,
      "name": "Ava Chen",
      "object": "string",
      "rank": 1,
      "result": [
        "string"
      ],
      "slug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | object |  |
| `creditsPerEmail` | object |  |
| `creditsPerRow` | object |  |
| `defaultWorkerStats` | object |  |
| `description` | string |  |
| `emailWorkerStats` | object |  |
| `hasEmailVerification` | boolean |  |
| `hasIssues` | boolean |  |
| `icon` | string |  |
| `id` | string |  |
| `input` | array<object> |  |
| `isAvailable` | boolean |  |
| `isPremium` | boolean |  |
| `isPublic` | boolean |  |
| `maxConcurrency` | number |  |
| `name` | string |  |
| `object` | string |  |
| `rank` | number |  |
| `result` | array<string> |  |
| `slug` | string |  |

## Native endpoint

Through the native LOBSTR.IO API, this operation is `GET /v1/crawlers/:crawler_hash` (base URL `https://api.lobstr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-crawler-details.md) for the provider-specific parameters and requirements.

