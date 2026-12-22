# Streak: List Pipeline Fields

Retrieves pipeline fields from Streak.

```
POST https://connect.mindcloud.co/v2/universal/apps/streak/actions/list-pipeline-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Streak `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/streak/actions/list-pipeline-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pipelineKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/streak/actions/list-pipeline-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pipelineKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pipelineKey` | string | yes | The key of the pipeline. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "key": "string",
      "lastUpdatedTimestamp": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `key` | string | The field key. |
| `lastUpdatedTimestamp` | date | When the field was last updated. |
| `name` | string | The field name. |
| `type` | string | The field type. |

## Native endpoint

Through the native Streak API, this operation is `GET /api/v1/pipelines/:pipelineKey/fields` (base URL `https://api.streak.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pipeline-fields.md) for the provider-specific parameters and requirements.

