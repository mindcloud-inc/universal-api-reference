# Starburst Galaxy: Get schema discovery



```
POST https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-schema-discovery/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Starburst Galaxy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-schema-discovery/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "schemaDiscoveryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-schema-discovery/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "schemaDiscoveryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `schemaDiscoveryId` | string | yes | Starburst Galaxy schema discovery ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "catalogId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "errors": [
        "string"
      ],
      "finishedAt": "2026-05-07T12:00:00.000Z",
      "schemaDiscoveryId": "string",
      "startedAt": "2026-05-07T12:00:00.000Z",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `catalogId` | string | Catalog ID. |
| `createdAt` | date | Time when schema discovery was created. |
| `errors` | array<string> | Errors that prevented schema discovery from finishing. |
| `finishedAt` | date | Time when schema discovery finished. |
| `schemaDiscoveryId` | string | Schema discovery ID. |
| `startedAt` | date | Time when schema discovery started. |
| `status` | string | Schema discovery status. |

## Native endpoint

Through the native Starburst Galaxy API, this operation is `GET /public/api/v1/schemaDiscovery/{schemaDiscoveryId}` (base URL `https://mindcloud.galaxy.starburst.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schema-discovery.md) for the provider-specific parameters and requirements.

