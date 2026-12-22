# Porsline: Get Survey Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/porsline/actions/get-survey-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Porsline `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/porsline/actions/get-survey-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "survey_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/porsline/actions/get-survey-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "survey_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `survey_id` | number | yes | The id of the target survey. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authenticationNeeded": true,
      "codeAuth": true,
      "codeAuthCount": 1,
      "editResponseEnabled": true,
      "hideProgressbar": true,
      "localStorageIsEnabled": true,
      "noSpam": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticationNeeded` | boolean | Whether authentication is required. |
| `codeAuth` | boolean | Whether code authentication is enabled. |
| `codeAuthCount` | number | Authentication code count. |
| `editResponseEnabled` | boolean | Whether response editing is enabled. |
| `hideProgressbar` | boolean | Whether the progress bar is hidden. |
| `localStorageIsEnabled` | boolean | Whether local storage is enabled. |
| `noSpam` | boolean | Whether single-response browser protection is enabled. |

## Native endpoint

Through the native Porsline API, this operation is `GET /api/surveys/:survey_id/settings/` (base URL `https://survey.porsline.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-survey-settings.md) for the provider-specific parameters and requirements.

