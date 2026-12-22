# RapidAPI: List Entity Roles

Retrieves roles for an entity in RapidAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/rapidAPI/actions/list-entity-roles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RapidAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rapidAPI/actions/list-entity-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rapidAPI/actions/list-entity-roles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityId` | string | yes | RapidAPI entity ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "orgId": "string",
      "role": {
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `orgId` | string |  |
| `role.name` | string |  |

## Native endpoint

Through the native RapidAPI API, this operation is `GET /admin/entities/{entityId}/roles` (base URL `{{credentials.baseUrlRest}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entity-roles.md) for the provider-specific parameters and requirements.

