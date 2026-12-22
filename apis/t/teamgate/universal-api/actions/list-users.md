# Teamgate: List Users

Retrieves users from Teamgate.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teamgate `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "accountUrl": "https://example.com",
      "created": {
        "time": "string"
      },
      "currencies": [
        {
          "fullRate": "string",
          "iso": "string",
          "name": "Ava Chen",
          "rate": "string",
          "symbol": "string"
        }
      ],
      "defaultCurrency": "string",
      "email": "ava@example.com",
      "id": 1,
      "isActive": "string",
      "language": {
        "code": "string",
        "name": "Ava Chen"
      },
      "lastLogin": {
        "time": "string"
      },
      "locale": "string",
      "name": "Ava Chen",
      "permissions": {
        "companies": [
          {}
        ],
        "deals": [
          {}
        ],
        "events": [
          {}
        ],
        "leads": [
          {}
        ],
        "people": [
          {}
        ],
        "settingsUsersGroups": [
          {}
        ]
      },
      "picture": {
        "large": "string",
        "medium": "string",
        "small": "string"
      },
      "role": "string",
      "surname": "Ava Chen",
      "timeZone": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountUrl` | string |  |
| `created.time` | string |  |
| `currencies[].fullRate` | string |  |
| `currencies[].iso` | string |  |
| `currencies[].name` | string |  |
| `currencies[].rate` | string |  |
| `currencies[].symbol` | string |  |
| `defaultCurrency` | string |  |
| `email` | string |  |
| `id` | number |  |
| `isActive` | string |  |
| `language.code` | string |  |
| `language.name` | string |  |
| `lastLogin.time` | string |  |
| `locale` | string |  |
| `name` | string |  |
| `permissions.companies[]` | object |  |
| `permissions.deals[]` | object |  |
| `permissions.events[]` | object |  |
| `permissions.leads[]` | object |  |
| `permissions.people[]` | object |  |
| `permissions.settingsUsersGroups[]` | object |  |
| `picture.large` | string |  |
| `picture.medium` | string |  |
| `picture.small` | string |  |
| `role` | string |  |
| `surname` | string |  |
| `timeZone` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Teamgate API, this operation is `GET /users` (base URL `https://api.teamgate.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

