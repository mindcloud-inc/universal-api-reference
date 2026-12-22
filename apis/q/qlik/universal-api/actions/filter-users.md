# Qlik: Filter Users

Finds users in Qlik by advanced filter query.

```
POST https://connect.mindcloud.co/v2/universal/apps/qlik/actions/filter-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qlik `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qlik/actions/filter-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filter": "email eq \"user@example.com\""
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qlik/actions/filter-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filter": "email eq \"user@example.com\""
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
| `filter` | string | yes | SCIM filter expression for matching users. Example: `email eq "user@example.com"`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "email": "ava@example.com",
          "id": "string",
          "name": "Ava Chen",
          "status": "string",
          "tenantId": "string"
        }
      ],
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].email` | string |  |
| `data[].id` | string |  |
| `data[].name` | string |  |
| `data[].status` | string |  |
| `data[].tenantId` | string |  |
| `totalResults` | number |  |

## Native endpoint

Through the native Qlik API, this operation is `POST /api/v1/users/actions/filter` (base URL `https://{{credentials.tenantHost}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/filter-users.md) for the provider-specific parameters and requirements.

