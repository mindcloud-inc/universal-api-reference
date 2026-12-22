# InfluxDB Cloud: List Authorizations

Retrieves authorizations from InfluxDB Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/influxDBCloud/actions/list-authorizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InfluxDB Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/influxDBCloud/actions/list-authorizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/influxDBCloud/actions/list-authorizations/run', {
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
| `limit` | number | no | Maximum number of authorizations to return. Default: `1`. |
| `orgId` | string | no | Organization ID to scope the authorization list. Default: `{{credentials.orgId}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "links": {},
      "org": "string",
      "orgID": "string",
      "permissions": [
        {}
      ],
      "status": "string",
      "token": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": "string",
      "userID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `description` | string |  |
| `id` | string |  |
| `links` | object |  |
| `org` | string |  |
| `orgID` | string |  |
| `permissions` | array<object> |  |
| `status` | string |  |
| `token` | string |  |
| `updatedAt` | date |  |
| `user` | string |  |
| `userID` | string |  |

## Native endpoint

Through the native InfluxDB Cloud API, this operation is `GET /authorizations` (base URL `https://us-east-1-1.aws.cloud2.influxdata.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-authorizations.md) for the provider-specific parameters and requirements.

