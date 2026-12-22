# Leadspicker: List Project People

Retrieves people for a project in Leadspicker.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/list-project-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leadspicker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/list-project-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/list-project-people/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Leadspicker project identifier. |
| `page` | number | no | Page number for project people. Default: `1`. |
| `pageSize` | number | no | Number of project people per page. Default: `10`. |
| `query` | string | no | Search project people. |
| `orderBy` | list<string> | no | Sort project people by created or -created. One of: `0`, `1`. Default: `created`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "items": [
        {}
      ],
      "to_select_ids": [
        1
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
| `items` | array<object> |  |
| `to_select_ids` | array<number> |  |

## Native endpoint

Through the native Leadspicker API, this operation is `GET /app/sb/api/projects/:project_id/people` (base URL `https://app.leadspicker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-people.md) for the provider-specific parameters and requirements.

