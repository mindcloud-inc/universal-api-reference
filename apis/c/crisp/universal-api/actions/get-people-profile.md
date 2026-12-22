# Crisp: Get People Profile

Retrieves a people profile from Crisp.

```
POST https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-people-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crisp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-people-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string",
    "peopleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-people-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string",
      "peopleId": "string"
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
| `peopleId` | string | yes | The people identifier or email |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": {},
      "company": {},
      "createdAt": 1,
      "email": "ava@example.com",
      "peopleId": "string",
      "person": {},
      "segments": [
        "string"
      ],
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | object |  |
| `company` | object |  |
| `createdAt` | number |  |
| `email` | string |  |
| `peopleId` | string |  |
| `person` | object |  |
| `segments` | array<string> |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native Crisp API, this operation is `GET /website/:website_id/people/profile/:people_id` (base URL `https://api.crisp.chat/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-people-profile.md) for the provider-specific parameters and requirements.

