# MoySklad: Get entity metadata

Retrieves the entity metadata from MoySklad.

```
POST https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-entity-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoySklad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-entity-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityType": "product"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-entity-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityType": "product"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityType` | string | yes | MoySklad entity type. Default: `product`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": [
        {}
      ],
      "meta": {},
      "states": [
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
| `attributes` | array<object> |  |
| `meta` | object |  |
| `states` | array<object> |  |

## Native endpoint

Through the native MoySklad API, this operation is `GET entity/:entityType/metadata` (base URL `https://api.moysklad.ru/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-entity-metadata.md) for the provider-specific parameters and requirements.

