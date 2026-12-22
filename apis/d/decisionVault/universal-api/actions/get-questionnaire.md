# DecisionVault: Get Questionnaire

Retrieves a questionnaire from DecisionVault by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/get-questionnaire/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DecisionVault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/get-questionnaire/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "questionnaireId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/get-questionnaire/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "questionnaireId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `questionnaireId` | string | yes | The questionnaire ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "id": "string",
      "internal_type": "string",
      "quest_approach": "string",
      "url_short_name": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `id` | string |  |
| `internal_type` | string |  |
| `quest_approach` | string |  |
| `url_short_name` | string |  |

## Native endpoint

Through the native DecisionVault API, this operation is `GET /questionnaires/:questionnaire_id` (base URL `https://api.decisionvault.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-questionnaire.md) for the provider-specific parameters and requirements.

