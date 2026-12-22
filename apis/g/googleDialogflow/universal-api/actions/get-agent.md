# Google Dialogflow: Get Agent

Retrieves an agent from Google Dialogflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/get-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Dialogflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/get-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "projects/my-project/locations/global/agents/agent-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/get-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "projects/my-project/locations/global/agents/agent-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Required Dialogflow agent resource name. Example: `projects/my-project/locations/global/agents/agent-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultLanguageCode": "string",
      "description": "string",
      "displayName": "Ava Chen",
      "enableSpellCorrection": true,
      "enableStackdriverLogging": true,
      "locked": true,
      "name": "Ava Chen",
      "startFlow": "string",
      "supportedLanguageCodes": [
        "string"
      ],
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultLanguageCode` | string |  |
| `description` | string |  |
| `displayName` | string |  |
| `enableSpellCorrection` | boolean |  |
| `enableStackdriverLogging` | boolean |  |
| `locked` | boolean |  |
| `name` | string |  |
| `startFlow` | string |  |
| `supportedLanguageCodes` | array<string> |  |
| `timeZone` | string |  |

## Native endpoint

Through the native Google Dialogflow API, this operation is `GET v3/:name` (base URL `https://dialogflow.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent.md) for the provider-specific parameters and requirements.

