# Soundee: Get Account

Retrieves your Soundee producer account details.

```
POST https://connect.mindcloud.co/v2/universal/apps/soundee/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Soundee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/soundee/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/soundee/actions/get-account/run', {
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
      "active": 1,
      "admin": 1,
      "avatar": {},
      "bio": "string",
      "color": "string",
      "country": {},
      "countryId": 1,
      "created": 1,
      "displayname": "Ava Chen",
      "email": "ava@example.com",
      "entityId": 1,
      "firstName": "Ava",
      "id": 1,
      "interaction": {},
      "isProducer": 1,
      "lastName": "Chen",
      "socials": [
        {}
      ],
      "subscription": {},
      "type": "string",
      "uploads": 1,
      "username": "Ava Chen",
      "vatNumber": "string",
      "verified": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | number |  |
| `admin` | number |  |
| `avatar` | object |  |
| `bio` | string |  |
| `color` | string |  |
| `country` | object |  |
| `countryId` | number |  |
| `created` | number |  |
| `displayname` | string |  |
| `email` | string |  |
| `entityId` | number |  |
| `firstName` | string |  |
| `id` | number |  |
| `interaction` | object |  |
| `isProducer` | number |  |
| `lastName` | string |  |
| `socials` | array<object> |  |
| `subscription` | object |  |
| `type` | string |  |
| `uploads` | number |  |
| `username` | string |  |
| `vatNumber` | string |  |
| `verified` | number |  |

## Native endpoint

Through the native Soundee API, this operation is `GET /` (base URL `https://api.soundee.com/me`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

