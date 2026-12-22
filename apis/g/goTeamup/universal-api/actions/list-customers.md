# GoTeamup: List Customers

Finds customers in GoTeamup.

```
POST https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/list-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoTeamup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/list-customers/run', {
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
      "count": 1,
      "next": {},
      "previous": {},
      "results": [
        {
          "createdAt": "string",
          "email": "ava@example.com",
          "family": {},
          "familyRole": {},
          "firstName": "Ava",
          "id": 1,
          "image": {},
          "isLead": true,
          "isStatusLocked": true,
          "lastName": "Chen",
          "leadSource": {},
          "object": "string",
          "participating": true,
          "provider": 1,
          "referralCode": {
            "code": "string",
            "shareUrl": "https://example.com"
          },
          "status": {},
          "visibility": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `next` | object |  |
| `previous` | object |  |
| `results[].createdAt` | string |  |
| `results[].email` | string |  |
| `results[].family` | object |  |
| `results[].familyRole` | object |  |
| `results[].firstName` | string |  |
| `results[].id` | number |  |
| `results[].image` | object |  |
| `results[].isLead` | boolean |  |
| `results[].isStatusLocked` | boolean |  |
| `results[].lastName` | string |  |
| `results[].leadSource` | object |  |
| `results[].object` | string |  |
| `results[].participating` | boolean |  |
| `results[].provider` | number |  |
| `results[].referralCode.code` | string |  |
| `results[].referralCode.shareUrl` | string |  |
| `results[].status` | object |  |
| `results[].visibility` | string |  |

## Native endpoint

Through the native GoTeamup API, this operation is `GET /customers` (base URL `https://goteamup.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customers.md) for the provider-specific parameters and requirements.

