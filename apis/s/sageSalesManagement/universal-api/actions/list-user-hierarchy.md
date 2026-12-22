# Sage Sales Management: List User Hierarchy

Retrieves the user hierarchy from Sage Sales Management.

```
POST https://connect.mindcloud.co/v2/universal/apps/sageSalesManagement/actions/list-user-hierarchy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sage Sales Management `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sageSalesManagement/actions/list-user-hierarchy/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sageSalesManagement/actions/list-user-hierarchy/run', {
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
| `id` | string | yes | User ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | User ID |

## Native endpoint

Through the native Sage Sales Management API, this operation is `GET /users/{{id}}/hierarchy` (base URL `https://api.forcemanager.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-hierarchy.md) for the provider-specific parameters and requirements.

