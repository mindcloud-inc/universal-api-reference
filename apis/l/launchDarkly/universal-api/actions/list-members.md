# LaunchDarkly: List Members

Retrieves account members from LaunchDarkly.

```
POST https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/list-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaunchDarkly `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/list-members/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/list-members/run', {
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
      "creationDate": 1,
      "customRoles": [
        {}
      ],
      "email": "ava@example.com",
      "excludedDashboards": [
        "string"
      ],
      "firstName": "Ava",
      "id": "string",
      "isBeta": true,
      "lastName": "Chen",
      "lastSeen": 1,
      "links": {},
      "mfa": "string",
      "pendingInvite": true,
      "role": "string",
      "verified": true,
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationDate` | number |  |
| `customRoles` | array<object> |  |
| `email` | string |  |
| `excludedDashboards` | array<string> |  |
| `firstName` | string |  |
| `id` | string |  |
| `isBeta` | boolean |  |
| `lastName` | string |  |
| `lastSeen` | number |  |
| `links` | object |  |
| `mfa` | string |  |
| `pendingInvite` | boolean |  |
| `role` | string |  |
| `verified` | boolean |  |
| `version` | number |  |

## Native endpoint

Through the native LaunchDarkly API, this operation is `GET /members` (base URL `https://app.launchdarkly.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-members.md) for the provider-specific parameters and requirements.

