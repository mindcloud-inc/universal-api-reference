# LambdaTest: List Builds

Retrieves builds from LambdaTest.

```
POST https://connect.mindcloud.co/v2/universal/apps/lambdaTest/actions/list-builds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LambdaTest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lambdaTest/actions/list-builds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lambdaTest/actions/list-builds/run', {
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
| `limit` | number | no | Maximum number of builds to return. |
| `offset` | number | no | Number of builds to skip before returning results. |
| `status` | string | no | Comma-separated LambdaTest build statuses to filter by. |
| `fromDate` | string | no | Start date in YYYY-MM-DD format. |
| `toDate` | string | no | End date in YYYY-MM-DD format. |
| `sort` | string | no | Sort expression such as asc.user_id or desc.end_time. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "message": "string",
      "Meta": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Builds returned by the query. |
| `message` | string | LambdaTest status message. |
| `Meta` | object | Pagination and organization metadata. |
| `status` | string | Request status. |

## Native endpoint

Through the native LambdaTest API, this operation is `GET /builds` (base URL `https://api.lambdatest.com/automation/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-builds.md) for the provider-specific parameters and requirements.

