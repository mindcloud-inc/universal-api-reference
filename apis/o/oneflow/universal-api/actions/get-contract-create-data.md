# Oneflow: Get Contract Create Data

Retrieves contract creation data from Oneflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/get-contract-create-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oneflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/get-contract-create-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/get-contract-create-data/run', {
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
| `extensionType` | string | no | Filter contract creation data by integration extension type. |
| `templateTypeId` | number | no | Filter contract creation data by template type ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Ava Chen",
      "templates": [
        {
          "id": 1,
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `name` | string |  |
| `templates[].id` | number |  |
| `templates[].name` | string |  |

## Native endpoint

Through the native Oneflow API, this operation is `GET /helpers/contract_create_data` (base URL `https://api.oneflow.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contract-create-data.md) for the provider-specific parameters and requirements.

