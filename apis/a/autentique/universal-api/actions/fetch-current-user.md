# Autentique: Fetch Current User

Retrieves the current user from Autentique.

```
POST https://connect.mindcloud.co/v2/universal/apps/autentique/actions/fetch-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Autentique `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autentique/actions/fetch-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autentique/actions/fetch-current-user/run', {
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
      "id": "string",
      "name": "Ava Chen",
      "organization": {
        "id": 1,
        "name": "Ava Chen",
        "uuid": "string"
      },
      "subscription": {
        "credits": 1,
        "documents": 1,
        "hasPremiumFeatures": true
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
| `id` | string |  |
| `name` | string |  |
| `organization.id` | number |  |
| `organization.name` | string |  |
| `organization.uuid` | string |  |
| `subscription.credits` | number |  |
| `subscription.documents` | number |  |
| `subscription.hasPremiumFeatures` | boolean |  |

## Native endpoint

Through the native Autentique API, this operation is `POST` (base URL `https://api.autentique.com.br/v2/graphql`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-current-user.md) for the provider-specific parameters and requirements.

