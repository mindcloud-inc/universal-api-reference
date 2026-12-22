# Datadog: Get SLO History

Retrieves service level objective history from Datadog.

```
POST https://connect.mindcloud.co/v2/universal/apps/datadog/actions/get-slo-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datadog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datadog/actions/get-slo-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sloId": "string",
    "fromTs": 1,
    "toTs": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datadog/actions/get-slo-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sloId": "string",
      "fromTs": 1,
      "toTs": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sloId` | string | yes | The ID of the service level objective. |
| `fromTs` | number | yes | Start of the history window in epoch seconds. |
| `toTs` | number | yes | End of the history window in epoch seconds. |
| `target` | number | no | Optional custom SLO target. |
| `applyCorrection` | boolean | no | Whether to apply SLO corrections. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "errors": [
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
| `data` | object | SLO history data returned by the request. |
| `errors` | array<object> | Errors returned while querying SLO history. |

## Native endpoint

Through the native Datadog API, this operation is `GET /api/v1/slo/:slo_id/history` (base URL `https://api.us5.datadoghq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-slo-history.md) for the provider-specific parameters and requirements.

