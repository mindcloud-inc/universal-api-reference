# Contacts+: Get Account

Retrieves current account details from Contacts+.

```
POST https://connect.mindcloud.co/v2/universal/apps/contacts/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Contacts+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contacts/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contacts/actions/get-account/run', {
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
      "accountId": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "emails": [
        {
          "type": "ava@example.com",
          "value": "ava@example.com"
        }
      ],
      "profileData": {
        "name": {
          "familyName": "Ava Chen",
          "givenName": "Ava Chen"
        },
        "photos": [
          {
            "type": "string",
            "value": "string"
          }
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `created` | date |  |
| `emails[].type` | string |  |
| `emails[].value` | string |  |
| `profileData.name.familyName` | string |  |
| `profileData.name.givenName` | string |  |
| `profileData.photos[].type` | string |  |
| `profileData.photos[].value` | string |  |

## Native endpoint

Through the native Contacts+ API, this operation is `POST /api/v1/account.get` (base URL `https://api.contactsplus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

