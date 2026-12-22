# RemOnline: Get Organization By ID

Retrieves an organization from RemOnline by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/remOnline/actions/get-organization-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RemOnline `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remOnline/actions/get-organization-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organization_id": "38077744"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/remOnline/actions/get-organization-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organization_id": "38077744"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organization_id` | number | yes | ID of the organization. Example: `38077744`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native RemOnline API returns.

## Native endpoint

Through the native RemOnline API, this operation is `GET /v2/contacts/organizations/:organization_id` (base URL `https://api.roapp.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-by-id.md) for the provider-specific parameters and requirements.

