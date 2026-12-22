# SurveySparrow: Export Translation

Retrieves a translation Excel file from SurveySparrow.

```
POST https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/export-translation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SurveySparrow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/export-translation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": 1,
    "languageCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/export-translation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": 1,
      "languageCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | number | yes | Survey ID |
| `languageCode` | string | yes | Language code |
| `includeLabels` | boolean | no | Include labels in export |

## Response

```json
{
  "success": true,
  "data": [
    {
      "translation_file": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `translation_file` | string |  |

## Native endpoint

Through the native SurveySparrow API, this operation is `GET /translation/export` (base URL `https://api.surveysparrow.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-translation.md) for the provider-specific parameters and requirements.

