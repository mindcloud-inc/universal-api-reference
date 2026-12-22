# Shipcloud: Get Manifest

Retrieves a manifest from Shipcloud by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/get-manifest/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipcloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/get-manifest/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/get-manifest/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Shipcloud manifest identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier": "string",
      "carrier_reference_number": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "documents": [
        {}
      ],
      "id": "string",
      "posting_hub_address": {},
      "reference_number": "string",
      "shipments": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier` | string |  |
| `carrier_reference_number` | string |  |
| `created_at` | date |  |
| `documents` | array<object> |  |
| `id` | string |  |
| `posting_hub_address` | object |  |
| `reference_number` | string |  |
| `shipments` | array<object> |  |

## Native endpoint

Through the native Shipcloud API, this operation is `GET /manifests/:id` (base URL `https://api.shipcloud.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-manifest.md) for the provider-specific parameters and requirements.

