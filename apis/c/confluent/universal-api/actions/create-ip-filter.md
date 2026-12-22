# Confluent: Create IP Filter

Creates a new IP filter in Confluent Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/confluent/actions/create-ip-filter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Confluent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/confluent/actions/create-ip-filter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filterName": "Ava Chen",
    "resourceGroup": "string",
    "ipGroups[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/confluent/actions/create-ip-filter/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filterName": "Ava Chen",
      "resourceGroup": "string",
      "ipGroups[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterName` | string | yes |  |
| `resourceGroup` | string | yes |  |
| `resourceScope` | string | no |  |
| `operationGroups[]` | array<string> | no |  |
| `ipGroups[]` | array<object> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiVersion": "string",
      "filterName": "Ava Chen",
      "id": "string",
      "ipGroups": [
        {}
      ],
      "kind": "string",
      "metadata": {},
      "operationGroups": [
        {}
      ],
      "resourceGroup": "string",
      "resourceScope": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiVersion` | string |  |
| `filterName` | string |  |
| `id` | string |  |
| `ipGroups` | array<object> |  |
| `kind` | string |  |
| `metadata` | object |  |
| `operationGroups` | array<object> |  |
| `resourceGroup` | string |  |
| `resourceScope` | string |  |

## Native endpoint

Through the native Confluent API, this operation is `POST /iam/v2/ip-filters` (base URL `https://api.confluent.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-ip-filter.md) for the provider-specific parameters and requirements.

