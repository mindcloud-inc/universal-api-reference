# GoSquared: List Smart Group People

Retrieves people from a GoSquared smart group.

```
POST https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/list-smart-group-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoSquared `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/list-smart-group-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/list-smart-group-people/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string"
    },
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
| `groupId` | string | yes | The identifier of the Smart Group whose People should be listed. |
| `query` | string | no | The query term used to search within the Smart Group. |
| `fields` | string | no | A comma-delimited list of fields to include in each result row. Default: `id,email,name`. |
| `presenter` | string | no | Modifies the response data structure. Default: `plain`. |
| `dateFormat` | string | no | Moment-compatible format for returned date values. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "id": "string",
      "Links": [
        {}
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Primary email for the person. |
| `id` | string | GoSquared person identifier. |
| `Links` | array<object> | Provider link metadata returned for related person resources. |
| `name` | string | Display name for the person. |

## Native endpoint

Through the native GoSquared API, this operation is `GET people/v1/smartgroups/:groupID/people` (base URL `https://api.gosquared.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-smart-group-people.md) for the provider-specific parameters and requirements.

