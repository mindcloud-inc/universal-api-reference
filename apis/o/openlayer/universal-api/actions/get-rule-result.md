# Openlayer: Get Rule Result

Retrieves a rule result from Openlayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-rule-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Openlayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-rule-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ruleResultId": "ddc5207c-9b56-47a1-a273-1c5068867b6d"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-rule-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ruleResultId": "ddc5207c-9b56-47a1-a273-1c5068867b6d"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ruleResultId` | string | yes | Openlayer rule result ID. Default: `ddc5207c-9b56-47a1-a273-1c5068867b6d`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateCreated": "string",
      "dateLastEvaluated": "string",
      "dateOfNextEvaluation": "string",
      "dateUpdated": "string",
      "id": "string",
      "projectId": "string",
      "ruleId": "string",
      "status": "string",
      "statusMessage": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateCreated` | string |  |
| `dateLastEvaluated` | string |  |
| `dateOfNextEvaluation` | string |  |
| `dateUpdated` | string |  |
| `id` | string |  |
| `projectId` | string |  |
| `ruleId` | string |  |
| `status` | string |  |
| `statusMessage` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Openlayer API, this operation is `GET /rule-results/:ruleResultId` (base URL `https://api.openlayer.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rule-result.md) for the provider-specific parameters and requirements.

