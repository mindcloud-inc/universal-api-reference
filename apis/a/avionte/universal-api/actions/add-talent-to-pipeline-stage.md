# Avionte: Add Talent to Pipeline Stage



```
POST https://connect.mindcloud.co/v2/universal/apps/avionte/actions/add-talent-to-pipeline-stage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avionte `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avionte/actions/add-talent-to-pipeline-stage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobActivityName": "Ava Chen",
    "jobId": "string",
    "talentId": "string",
    "stageType": "string",
    "stagedDate": "string",
    "jobActivityDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avionte/actions/add-talent-to-pipeline-stage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobActivityName": "Ava Chen",
      "jobId": "string",
      "talentId": "string",
      "stageType": "string",
      "stagedDate": "string",
      "jobActivityDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobActivityName` | string | yes |  |
| `jobId` | string | yes |  |
| `talentId` | string | yes |  |
| `stageType` | string | yes |  |
| `stagedDate` | string | yes |  |
| `jobActivityDate` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Avionte API returns.

## Native endpoint

Through the native Avionte API, this operation is `POST front-office/v1/pipeline/talent-stage/add` (base URL `https://api.avionte.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-talent-to-pipeline-stage.md) for the provider-specific parameters and requirements.

