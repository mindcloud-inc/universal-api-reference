# Wisewand: Get entity counts summary

Retrieves entity count summaries from your Wisewand workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/get-entity-counts-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wisewand `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/get-entity-counts-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/get-entity-counts-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | no | Wisewand query parameter `projectId`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "articles": 1,
      "categorypages": 1,
      "discoverarticles": 1,
      "productpages": 1,
      "rssfeedtriggers": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `articles` | number |  |
| `categorypages` | number |  |
| `discoverarticles` | number |  |
| `productpages` | number |  |
| `rssfeedtriggers` | number |  |
| `total` | number |  |

## Native endpoint

Through the native Wisewand API, this operation is `GET /v1/entities/summary/` (base URL `https://api.wisewand.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-entity-counts-summary.md) for the provider-specific parameters and requirements.

