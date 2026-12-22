# Astra: List Available Regions

Retrieves available Astra serverless regions.

```
POST https://connect.mindcloud.co/v2/universal/apps/astra/actions/list-available-regions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Astra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/astra/actions/list-available-regions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/astra/actions/list-available-regions/run', {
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
| `filterByOrg` | boolean | no | When true, return only regions enabled for the caller organization. |
| `regionType` | string | no | Optional region type filter such as all or vector. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "classification": "string",
      "cloudProvider": "string",
      "displayName": "Ava Chen",
      "enabled": true,
      "name": "Ava Chen",
      "pcu_types": [
        {}
      ],
      "region_type": "string",
      "reservedForQualifiedUsers": true,
      "zone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classification` | string | The region classification. |
| `cloudProvider` | string | The cloud provider. |
| `displayName` | string | The user-facing region name. |
| `enabled` | boolean | Whether the region is enabled. |
| `name` | string | The region code. |
| `pcu_types` | array<object> | Available PCU shapes in the region. |
| `region_type` | string | The Astra region type. |
| `reservedForQualifiedUsers` | boolean | Whether the region is reserved for qualified users. |
| `zone` | string | The broad geography zone. |

## Native endpoint

Through the native Astra API, this operation is `GET /v2/regions/serverless` (base URL `https://api.astra.datastax.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-regions.md) for the provider-specific parameters and requirements.

