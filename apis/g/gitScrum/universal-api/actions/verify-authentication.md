# GitScrum: Verify Authentication

Retrieves the authenticated GitScrum account details.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/verify-authentication/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitScrum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/verify-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/verify-authentication/run', {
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
      "avatar": "string",
      "country_id": 1,
      "created_at": {},
      "email_offers": true,
      "email_product_updates": true,
      "email_weekly": true,
      "headline": "string",
      "id": 1,
      "language": "string",
      "location": "string",
      "name": "Ava Chen",
      "onboarding_completed": true,
      "onboarding_started": true,
      "presence_status": "string",
      "theme": "string",
      "timezone_id": 1,
      "timezone_name": "Ava Chen",
      "username": "Ava Chen",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | string |  |
| `country_id` | number |  |
| `created_at` | object |  |
| `email_offers` | boolean |  |
| `email_product_updates` | boolean |  |
| `email_weekly` | boolean |  |
| `headline` | string |  |
| `id` | number |  |
| `language` | string |  |
| `location` | string |  |
| `name` | string |  |
| `onboarding_completed` | boolean |  |
| `onboarding_started` | boolean |  |
| `presence_status` | string |  |
| `theme` | string |  |
| `timezone_id` | number |  |
| `timezone_name` | string |  |
| `username` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native GitScrum API, this operation is `POST /auth/me` (base URL `https://services.gitscrum.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-authentication.md) for the provider-specific parameters and requirements.

