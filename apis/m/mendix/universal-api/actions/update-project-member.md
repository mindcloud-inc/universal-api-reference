# Mendix: Update Project Member

Updates a project team member in Mendix.

```
POST https://connect.mindcloud.co/v2/universal/apps/mendix/actions/update-project-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendix/actions/update-project-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "d92064a5-b1fd-4be4-97db-53fc90201d1c",
    "userId": "6f173f40-9e5d-4be0-b698-9ab965c0a31d"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendix/actions/update-project-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "d92064a5-b1fd-4be4-97db-53fc90201d1c",
      "userId": "6f173f40-9e5d-4be0-b698-9ab965c0a31d"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The unique identifier of a project. Example: `d92064a5-b1fd-4be4-97db-53fc90201d1c`. |
| `userId` | string | yes | The unique identifier of a user. Example: `6f173f40-9e5d-4be0-b698-9ab965c0a31d`. |
| `attributes[]` | array<object> | no | Array of member attributes to change. Documented keys include roleId, isPinned, and isWatching. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Mendix documents no response body for this successful operation; this connector field represents request completion. |

## Native endpoint

Through the native Mendix API, this operation is `PATCH /projects/:projectId/members/:userId` (base URL `https://projects-api.home.mendix.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-project-member.md) for the provider-specific parameters and requirements.

