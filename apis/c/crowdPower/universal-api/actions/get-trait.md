# CrowdPower: Get Trait

Retrieves a trait from CrowdPower.

```
POST https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-trait/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CrowdPower `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-trait/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "traitId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-trait/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "traitId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `traitId` | string | yes | Trait identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": 1,
      "deleted_at": 1,
      "description": "string",
      "editable": true,
      "field": "string",
      "format": "string",
      "id": "string",
      "name": "Ava Chen",
      "sort": 1,
      "type": "string",
      "updated_at": 1,
      "visibility": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | number |  |
| `deleted_at` | number |  |
| `description` | string |  |
| `editable` | boolean |  |
| `field` | string |  |
| `format` | string |  |
| `id` | string |  |
| `name` | string |  |
| `sort` | number |  |
| `type` | string |  |
| `updated_at` | number |  |
| `visibility` | object |  |

## Native endpoint

Through the native CrowdPower API, this operation is `GET traits/:trait_id` (base URL `https://api.crowdpower.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-trait.md) for the provider-specific parameters and requirements.

