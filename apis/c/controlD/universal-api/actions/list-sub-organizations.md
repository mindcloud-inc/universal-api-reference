# Control D: List Sub-Organizations



```
POST https://connect.mindcloud.co/v2/universal/apps/controlD/actions/list-sub-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Control D `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/controlD/actions/list-sub-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/controlD/actions/list-sub-organizations/run', {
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
      "address": "string",
      "contact_email": "ava@example.com",
      "contact_name": "Ava Chen",
      "date": "string",
      "max_legacy_resolvers": 1,
      "max_profiles": 1,
      "max_routers": 1,
      "max_users": 1,
      "members": {},
      "name": "Ava Chen",
      "parent_org": {},
      "parent_profile": {},
      "PK": "string",
      "profiles": {},
      "routers": {},
      "stats_endpoint": "string",
      "status": 1,
      "sub_organizations": {},
      "twofa_req": 1,
      "users": {},
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `contact_email` | string |  |
| `contact_name` | string |  |
| `date` | string |  |
| `max_legacy_resolvers` | number |  |
| `max_profiles` | number |  |
| `max_routers` | number |  |
| `max_users` | number |  |
| `members` | object |  |
| `name` | string |  |
| `parent_org` | object |  |
| `parent_profile` | object |  |
| `PK` | string |  |
| `profiles` | object |  |
| `routers` | object |  |
| `stats_endpoint` | string |  |
| `status` | number |  |
| `sub_organizations` | object |  |
| `twofa_req` | number |  |
| `users` | object |  |
| `website` | string |  |

## Native endpoint

Through the native Control D API, this operation is `GET /organizations/sub_organizations` (base URL `https://api.controld.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sub-organizations.md) for the provider-specific parameters and requirements.

