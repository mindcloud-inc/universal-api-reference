# InstantCard: Get My Profile

Retrieves the authenticated user profile from InstantCard.

```
POST https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/get-my-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InstantCard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/get-my-profile/run', {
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
      "email": "ava@example.com",
      "id": 1,
      "organization": {
        "organizationId": 1,
        "organizationName": "Ava Chen"
      },
      "organizationId": 1,
      "organizationName": "Ava Chen",
      "settings": {
        "fullName": "Ava Chen",
        "notifications": {
          "orderConfirmation": true,
          "orderPrintedConfirmation": true
        },
        "pageSize": 1,
        "showPhoto": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `id` | number |  |
| `organization.organizationId` | number |  |
| `organization.organizationName` | string |  |
| `organizationId` | number |  |
| `organizationName` | string |  |
| `settings.fullName` | string |  |
| `settings.notifications.orderConfirmation` | boolean |  |
| `settings.notifications.orderPrintedConfirmation` | boolean |  |
| `settings.pageSize` | number |  |
| `settings.showPhoto` | boolean |  |

## Native endpoint

Through the native InstantCard API, this operation is `GET /api/v2/profile/me` (base URL `https://core.instantcard.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-profile.md) for the provider-specific parameters and requirements.

