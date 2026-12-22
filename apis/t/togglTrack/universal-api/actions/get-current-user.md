# Toggl Track: Get Current User

Retrieves the current user from Toggl Track.

```
POST https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toggl Track `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/get-current-user/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `withRelatedData` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiToken": "string",
      "at": "string",
      "authorizationUpdatedAt": "string",
      "beginningOfWeek": 1,
      "countryId": 1,
      "createdAt": "string",
      "defaultWorkspaceId": 1,
      "email": "ava@example.com",
      "fullname": "Ava Chen",
      "hasPassword": true,
      "id": 1,
      "imageUrl": "https://example.com",
      "oauthProviders": [
        "string"
      ],
      "openidEmail": {},
      "openidEnabled": true,
      "timezone": "string",
      "togglAccountsId": "string",
      "twoFaEnabled": true,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiToken` | string |  |
| `at` | string |  |
| `authorizationUpdatedAt` | string |  |
| `beginningOfWeek` | number |  |
| `countryId` | number |  |
| `createdAt` | string |  |
| `defaultWorkspaceId` | number |  |
| `email` | string |  |
| `fullname` | string |  |
| `hasPassword` | boolean |  |
| `id` | number |  |
| `imageUrl` | string |  |
| `oauthProviders[]` | string |  |
| `openidEmail` | object |  |
| `openidEnabled` | boolean |  |
| `timezone` | string |  |
| `togglAccountsId` | string |  |
| `twoFaEnabled` | boolean |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Toggl Track API, this operation is `GET /api/v9/me` (base URL `https://api.track.toggl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

