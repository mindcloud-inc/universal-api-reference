# Gupshup: Update Business Profile Details

Updates business profile details in Gupshup.

```
POST https://connect.mindcloud.co/v2/universal/apps/gupshup/actions/update-business-profile-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gupshup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gupshup/actions/update-business-profile-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gupshup/actions/update-business-profile-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Gupshup app ID. |
| `description` | string | no | Business profile description. |
| `email` | string | no | Business email address. |
| `address` | object | no | Business address details. |
| `websites[]` | array<string> | no | Business website URLs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Gupshup response message. |
| `status` | string | Update status returned by Gupshup. |

## Native endpoint

Through the native Gupshup API, this operation is `PUT /wa/app/{appId}/business/profile` (base URL `https://api.gupshup.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-business-profile-details.md) for the provider-specific parameters and requirements.

