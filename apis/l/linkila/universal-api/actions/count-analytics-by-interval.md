# Linkila: Count Analytics By Interval

Retrieves Linkila analytics counts by time interval.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkila/actions/count-analytics-by-interval/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Linkila `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkila/actions/count-analytics-by-interval/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "granularity": "string",
    "startTimestamp": "2026-05-07T12:00:00.000Z",
    "endTimestamp": "2026-05-07T12:00:00.000Z",
    "timezoneName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkila/actions/count-analytics-by-interval/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "granularity": "string",
      "startTimestamp": "2026-05-07T12:00:00.000Z",
      "endTimestamp": "2026-05-07T12:00:00.000Z",
      "timezoneName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `granularity` | string | yes | Required interval granularity. Official values: day, hour, minute. |
| `startTimestamp` | date | yes | Required ISO date-time start timestamp for the analytics interval. |
| `endTimestamp` | date | yes | Required ISO date-time end timestamp for the analytics interval. |
| `timezoneName` | string | yes | Required IANA timezone name used to group interval counts. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | object | no | Optional Linkila analytics filter object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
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
| `data` | array<object> | Analytics interval rows with datetime and visits. |

## Native endpoint

Through the native Linkila API, this operation is `POST /analytics/countByInterval` (base URL `https://app.linkila.com/integrations/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-analytics-by-interval.md) for the provider-specific parameters and requirements.

