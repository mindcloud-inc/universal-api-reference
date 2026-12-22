# Socie: List Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/socie/actions/list-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socie `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socie/actions/list-groups/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socie/actions/list-groups/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of groups to return. |
| `skip` | number | no | Number of groups to skip before returning results. |
| `sort` | string | no | Sort fields in Socie format, for example name:asc. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isVisibleInApp": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string | The group color hex code. |
| `createdAt` | date | When the group was created in Socie. |
| `id` | string | The Socie group id. |
| `isVisibleInApp` | boolean | Whether the group is visible in the Socie app. |
| `name` | string | The group name. |

## Native endpoint

Through the native Socie API, this operation is `GET /api/v1/groups` (base URL `https://api.socie.nl`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-groups.md) for the provider-specific parameters and requirements.

