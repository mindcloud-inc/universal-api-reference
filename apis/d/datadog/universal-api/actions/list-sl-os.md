# Datadog: List SLOs

Retrieves service level objectives from Datadog.

```
POST https://connect.mindcloud.co/v2/universal/apps/datadog/actions/list-sl-os/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datadog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datadog/actions/list-sl-os/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datadog/actions/list-sl-os/run', {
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
| `ids` | string | no | Comma-separated SLO IDs. |
| `query` | string | no | Filter SLOs by name. |
| `tagsQuery` | string | no | Filter SLOs by a tag query. |
| `metricsQuery` | string | no | Filter SLOs by numerator and denominator query. |
| `limit` | number | no | Maximum number of SLOs to return. |
| `offset` | number | no | Offset for SLO pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "error": "string",
      "metadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Service level objectives returned by the request. |
| `error` | string | Error returned by the API, if any. |
| `metadata` | object | Metadata for the SLO list response. |

## Native endpoint

Through the native Datadog API, this operation is `GET /api/v1/slo` (base URL `https://api.us5.datadoghq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sl-os.md) for the provider-specific parameters and requirements.

