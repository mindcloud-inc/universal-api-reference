# InfluxDB Cloud: Get Organization Usage

Retrieves organization usage from InfluxDB Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/influxDBCloud/actions/get-organization-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InfluxDB Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/influxDBCloud/actions/get-organization-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "{{credentials.orgId}}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/influxDBCloud/actions/get-organization-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "{{credentials.orgId}}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | string | yes | InfluxDB organization ID. Default: `{{credentials.orgId}}`. |
| `start` | string | no | RFC3339 start time for the usage window. |
| `stop` | string | no | RFC3339 stop time for the usage window. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native InfluxDB Cloud API returns.

## Native endpoint

Through the native InfluxDB Cloud API, this operation is `GET /orgs/:orgID/usage` (base URL `https://us-east-1-1.aws.cloud2.influxdata.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-usage.md) for the provider-specific parameters and requirements.

