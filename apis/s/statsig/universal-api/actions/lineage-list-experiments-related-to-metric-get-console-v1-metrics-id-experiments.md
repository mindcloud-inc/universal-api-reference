# Statsig: Lineage: List experiments related to Metric

Retrieves experiments related to a Statsig metric.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/lineage-list-experiments-related-to-metric-get-console-v1-metrics-id-experiments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/lineage-list-experiments-related-to-metric-get-console-v1-metrics-id-experiments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/lineage-list-experiments-related-to-metric-get-console-v1-metrics-id-experiments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | id |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `layerID` | string | no | Which layer to place the experiment into. |
| `idType` | string | no | The idType the experiment will be performed on |
| `teamID` | string | no | The team ID associated with the experiment, Enterprise only. |
| `status` | string | no | The current status of the experiment |
| `targetAppID` | string | no |  |
| `stale` | boolean | no | When true, only returns stale experiments. If omitted or false, returns all experiments. |
| `createdStartDate` | string | no | Expected valid date in the form of YYYY-MM-DD |
| `createdEndDate` | string | no | Expected valid date in the form of YYYY-MM-DD |
| `experimentType` | string | no | Filter by experiment type |
| `creatorName` | string | no | Name of the creator. |
| `creatorID` | string | no | ID of the user who created the entity. |
| `tags` | string | no | Filter by tags |
| `limit` | number | no | Results per page |
| `page` | number | no | Page number |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `GET /console/v1/metrics/{id}/experiments` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/lineage-list-experiments-related-to-metric-get-console-v1-metrics-id-experiments.md) for the provider-specific parameters and requirements.

