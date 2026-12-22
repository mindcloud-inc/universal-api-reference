# Devin: Get Self

Retrieves the authenticated user from Devin.

```
POST https://connect.mindcloud.co/v2/universal/apps/devin/actions/get-self/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Devin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devin/actions/get-self/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/devin/actions/get-self/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "org_id": "string",
      "principal_type": "string",
      "service_user_id": "string",
      "service_user_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `org_id` | string | Organization ID associated with the principal. |
| `principal_type` | string | Authenticated principal type. |
| `service_user_id` | string | Authenticated Devin service user ID. |
| `service_user_name` | string | Authenticated Devin service user name. |

## Native endpoint

Through the native Devin API, this operation is `GET /v3/self` (base URL `https://api.devin.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-self.md) for the provider-specific parameters and requirements.

