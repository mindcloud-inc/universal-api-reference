# OfficeMaps: Get Department Administrators

Retrieves administrators in an OfficeMaps department.

```
POST https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-department-administrators/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OfficeMaps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-department-administrators/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "departmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-department-administrators/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "departmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `departmentId` | string | yes | Department UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "page": 1,
      "pageSize": 1,
      "skip": 1,
      "sort": "string",
      "top": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Department administrators. |
| `page` | number | Current page when provided. |
| `pageSize` | number | Page size when provided. |
| `skip` | number | Skipped record count when provided. |
| `sort` | string | Applied sort expression. |
| `top` | number | Top record count when provided. |
| `total` | number | Total matching people. |

## Native endpoint

Through the native OfficeMaps API, this operation is `GET /v1/department/:departmentId/administrators` (base URL `https://api.officemaps.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-department-administrators.md) for the provider-specific parameters and requirements.

