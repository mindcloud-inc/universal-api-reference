# Crisp: Get Website Operator

Retrieves a website operator from Crisp.

```
POST https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-website-operator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crisp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-website-operator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-website-operator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string",
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `websiteId` | string | yes | The website identifier |
| `userId` | string | yes | The user identifier for operator |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availability": "string",
      "avatar": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "hasToken": true,
      "lastName": "Chen",
      "role": "string",
      "title": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availability` | string |  |
| `avatar` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `hasToken` | boolean |  |
| `lastName` | string |  |
| `role` | string |  |
| `title` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Crisp API, this operation is `GET /website/:website_id/operator/:user_id` (base URL `https://api.crisp.chat/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-website-operator.md) for the provider-specific parameters and requirements.

