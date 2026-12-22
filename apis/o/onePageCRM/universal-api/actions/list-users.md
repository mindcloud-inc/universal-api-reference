# OnePageCRM: List Users

Retrieves users from OnePageCRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/onePageCRM/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnePageCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onePageCRM/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onePageCRM/actions/list-users/run', {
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
      "accountRights": [
        "string"
      ],
      "accountRole": "string",
      "bccEmail": "ava@example.com",
      "companyName": "Ava Chen",
      "countryCode": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "googleContactsEmail": {},
      "id": "string",
      "lastName": "Chen",
      "photoUrl": "https://example.com",
      "virtualGroupId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountRights[]` | string |  |
| `accountRole` | string |  |
| `bccEmail` | string |  |
| `companyName` | string |  |
| `countryCode` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `googleContactsEmail` | object |  |
| `id` | string |  |
| `lastName` | string |  |
| `photoUrl` | string |  |
| `virtualGroupId` | string |  |

## Native endpoint

Through the native OnePageCRM API, this operation is `GET /users` (base URL `https://app.onepagecrm.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

