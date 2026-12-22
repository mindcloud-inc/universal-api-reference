# Leiga: List Project Members

Retrieves project members from Leiga with pagination.

```
POST https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-project-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leiga `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-project-members/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-project-members/run', {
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
| `projectId` | number | yes | Project ID |
| `keyword` | string | no | Keyword for search |
| `pageNumber` | number | no | Page Number |
| `pageSize` | number | no | Page Size |

## Response

```json
{
  "success": true,
  "data": [
    {
      "departmentVOList": [
        {}
      ],
      "head": "string",
      "orgEmail": "ava@example.com",
      "roleVOList": [
        {}
      ],
      "userId": 1,
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `departmentVOList` | array<object> | Department entries. |
| `head` | string | Member avatar URL. |
| `orgEmail` | string | Member email address. |
| `roleVOList` | array<object> | Project role entries. |
| `userId` | number | Member user ID. |
| `userName` | string | Member name. |

## Native endpoint

Through the native Leiga API, this operation is `GET /user/project-user-page` (base URL `https://app.leiga.com/openapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-members.md) for the provider-specific parameters and requirements.

