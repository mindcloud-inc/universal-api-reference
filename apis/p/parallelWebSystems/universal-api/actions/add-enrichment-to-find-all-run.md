# Parallel Web Systems: Add Enrichment to FindAll Run



```
POST https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/add-enrichment-to-find-all-run/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parallel Web Systems `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/add-enrichment-to-find-all-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "findallId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/add-enrichment-to-find-all-run/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "findallId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `findallId` | string | yes | The Parallel FindAll run ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "enrichments": {
        "processor": "string"
      },
      "entity_type": "string",
      "generator": "string",
      "match_conditions": {
        "description": "string",
        "name": "Ava Chen"
      },
      "match_limit": 1,
      "objective": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `enrichments.processor` | string | Enrichment processor. |
| `entity_type` | string | Entity type being matched. |
| `generator` | string | Candidate generator. |
| `match_conditions.description` | string | Match condition description. |
| `match_conditions.name` | string | Match condition name. |
| `match_limit` | number | Maximum number of candidate matches. |
| `objective` | string | FindAll objective. |

## Native endpoint

Through the native Parallel Web Systems API, this operation is `POST /v1beta/findall/runs/:findall_id/enrich` (base URL `https://api.parallel.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-enrichment-to-find-all-run.md) for the provider-specific parameters and requirements.

