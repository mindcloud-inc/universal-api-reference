# Instasent: Aggregate Audience



```
POST https://connect.mindcloud.co/v2/universal/apps/instasent/actions/aggregate-audience/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instasent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instasent/actions/aggregate-audience/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "string",
    "aggregations": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instasent/actions/aggregate-audience/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "string",
      "aggregations": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | Instasent project uid. Use the uid value from List Projects, not the internal project id. |
| `root` | object | no | Audience filter tree to aggregate. |
| `aggregations` | object | yes | Aggregation definition object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entities": {},
      "metadata": {
        "totalHits": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entities` | object | Aggregation result object keyed by the requested aggregation names |
| `metadata.totalHits` | number | Total number of audience contacts that matched the filter |

## Native endpoint

Through the native Instasent API, this operation is `POST /project/:project/audience/aggregations` (base URL `https://api.instasent.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/aggregate-audience.md) for the provider-specific parameters and requirements.

