# InfluxDB Cloud: List Telegrafs

Retrieves Telegrafs from InfluxDB Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/influxDBCloud/actions/list-telegrafs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InfluxDB Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/influxDBCloud/actions/list-telegrafs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/influxDBCloud/actions/list-telegrafs/run', {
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
| `limit` | number | no | Maximum number of Telegraf configurations to return. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "configurations": [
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
| `configurations` | array<object> |  |

## Native endpoint

Through the native InfluxDB Cloud API, this operation is `GET /telegrafs` (base URL `https://us-east-1-1.aws.cloud2.influxdata.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-telegrafs.md) for the provider-specific parameters and requirements.

