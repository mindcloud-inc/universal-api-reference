# OfficeMaps: Bulk Remove Department Administrators

Removes multiple administrators from a department in OfficeMaps.

```
POST https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/bulk-remove-department-administrators/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OfficeMaps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/bulk-remove-department-administrators/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "departmentId": "string",
    "operations[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/bulk-remove-department-administrators/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "departmentId": "string",
      "operations[]": [{}]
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
| `operations[]` | array<object> | yes | People to apply in the bulk request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "failure": true,
      "notFound": true,
      "success": true,
      "unauthorized": true,
      "value": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `failure` | boolean | Whether the request failed. |
| `notFound` | boolean | Whether the target record was not found. |
| `success` | boolean | Whether the request succeeded. |
| `unauthorized` | boolean | Whether the request was unauthorized. |
| `value` | array<object> | Per-person operation results. |

## Native endpoint

Through the native OfficeMaps API, this operation is `DELETE /v1/department/:departmentId/administrators` (base URL `https://api.officemaps.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-remove-department-administrators.md) for the provider-specific parameters and requirements.

