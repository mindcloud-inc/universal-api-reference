# Cerbo: Create Patient Questionnaire

Creates a new patient questionnaire in Cerbo.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/create-patient-questionnaire/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerbo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/create-patient-questionnaire/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "html_content": "string",
    "raw_data": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/create-patient-questionnaire/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "html_content": "string",
      "raw_data": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `patient_id` | number | no |  |
| `html_content` | string | yes | An HTML-formatted string that will serve as the human-readable version of the patient responses |
| `raw_data` | object | yes | An object with key-value pairs that will represent the structured data underlying the patient responses. This allows us to analyze their response-data. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `questionnaire_type` | string | no |  |
| `questionnaire_name` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cerbo API returns.

## Native endpoint

Through the native Cerbo API, this operation is `POST /patients/:patient_id/questionnaires` (base URL `https://{{credentials.tenant}}.md-hq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-patient-questionnaire.md) for the provider-specific parameters and requirements.

