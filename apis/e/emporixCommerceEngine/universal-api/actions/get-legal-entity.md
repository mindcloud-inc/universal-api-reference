# Emporix Commerce Engine: Get Legal Entity

Retrieves a legal entity from Emporix Commerce Engine.

```
POST https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-legal-entity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emporix Commerce Engine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-legal-entity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "legalEntityId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-legal-entity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "legalEntityId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `legalEntityId` | string | yes | The unique ID of the legal entity. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountLimit": {},
      "customerGroups": [
        {}
      ],
      "entitiesAddresses": [
        {}
      ],
      "id": "string",
      "legalInfo": {},
      "metadata": {},
      "name": "Ava Chen",
      "parentId": "string",
      "restrictions": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountLimit` | object |  |
| `customerGroups` | array<object> |  |
| `entitiesAddresses` | array<object> |  |
| `id` | string |  |
| `legalInfo` | object |  |
| `metadata` | object |  |
| `name` | string |  |
| `parentId` | string |  |
| `restrictions` | array<string> |  |
| `type` | string |  |

## Native endpoint

Through the native Emporix Commerce Engine API, this operation is `GET /customer-management/{{credentials.tenantId}}/legal-entities/:legalEntityId` (base URL `https://api.emporix.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-legal-entity.md) for the provider-specific parameters and requirements.

