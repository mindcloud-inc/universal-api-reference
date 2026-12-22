# Zoho Connect: Get All Network Members

Retrieves all network members from Zoho Connect.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-all-network-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-all-network-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scopeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-all-network-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scopeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scopeId` | string | yes | Network ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canFollow": "string",
      "emailId": "ava@example.com",
      "id": "string",
      "imageUrl": "https://example.com",
      "isFollowing": "string",
      "mobile": "string",
      "name": "Ava Chen",
      "role": "string",
      "status": "string",
      "type": "string",
      "workLocation": "string",
      "zuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canFollow` | string |  |
| `emailId` | string |  |
| `id` | string |  |
| `imageUrl` | string |  |
| `isFollowing` | string |  |
| `mobile` | string |  |
| `name` | string |  |
| `role` | string |  |
| `status` | string |  |
| `type` | string |  |
| `workLocation` | string |  |
| `zuid` | string |  |

## Native endpoint

Through the native Zoho Connect API, this operation is `GET /pulse/api/orgMembers` (base URL `https://connect.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-network-members.md) for the provider-specific parameters and requirements.

