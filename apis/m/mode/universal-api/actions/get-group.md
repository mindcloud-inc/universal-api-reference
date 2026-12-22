# Mode: Get Group

Get details for a specific group in a Mode workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/mode/actions/get-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mode/actions/get-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mode/actions/get-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupToken": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupToken` | string | yes | Mode group token. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataSourcesCount": 1,
      "description": "string",
      "groupType": "string",
      "Links": {},
      "managed": true,
      "memberCount": 1,
      "name": "Ava Chen",
      "spacesCount": 1,
      "state": "string",
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataSourcesCount` | number | Number of data sources associated with the group. |
| `description` | string | Group description. |
| `groupType` | string | Mode group type. |
| `Links` | object | Mode HAL links. |
| `managed` | boolean | Whether the group is managed. |
| `memberCount` | number | Number of members in the group. |
| `name` | string | Group name. |
| `spacesCount` | number | Number of collections associated with the group. |
| `state` | string | Group state. |
| `token` | string | Mode group token. |

## Native endpoint

Through the native Mode API, this operation is `GET /groups/[:groupToken]` (base URL `https://app.mode.com/api/{{credentials.workspace}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-group.md) for the provider-specific parameters and requirements.

