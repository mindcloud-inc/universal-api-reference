# ClickHouse: Get Activity



```
POST https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickHouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string",
    "activityId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string",
      "activityId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | ID of the requested organization. |
| `activityId` | string | yes | ID of the requested activity. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actorDetails": "string",
      "actorId": "string",
      "actorIpAddress": "string",
      "actorType": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "organizationId": "string",
      "serviceId": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actorDetails` | string | Actor details. |
| `actorId` | string | Actor ID. |
| `actorIpAddress` | string | Actor IP address, when present. |
| `actorType` | string | Actor type. |
| `createdAt` | date | Activity timestamp. |
| `id` | string | Activity ID. |
| `organizationId` | string | Organization ID. |
| `serviceId` | string | Service ID, when the activity is service-scoped. |
| `type` | string | Activity event type. |

## Native endpoint

Through the native ClickHouse API, this operation is `GET /v1/organizations/[:organizationId]/activities/[:activityId]` (base URL `https://api.clickhouse.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-activity.md) for the provider-specific parameters and requirements.

