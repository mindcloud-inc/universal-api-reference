# Confluent: List IP Filters

Retrieves IP filters from Confluent Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/confluent/actions/list-ip-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Confluent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/confluent/actions/list-ip-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/confluent/actions/list-ip-filters/run', {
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
| `resourceScope` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeParentScopes` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiVersion": "string",
      "data": [
        {
          "filterName": "Ava Chen",
          "id": "string",
          "ipGroups": [
            {}
          ],
          "operationGroups": [
            {}
          ],
          "resourceGroup": "string",
          "resourceScope": "string"
        }
      ],
      "kind": "string",
      "metadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiVersion` | string |  |
| `data` | array<object> |  |
| `data[].filterName` | string |  |
| `data[].id` | string |  |
| `data[].ipGroups` | array<object> |  |
| `data[].operationGroups` | array<object> |  |
| `data[].resourceGroup` | string |  |
| `data[].resourceScope` | string |  |
| `kind` | string |  |
| `metadata` | object |  |

## Native endpoint

Through the native Confluent API, this operation is `GET /iam/v2/ip-filters` (base URL `https://api.confluent.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ip-filters.md) for the provider-specific parameters and requirements.

