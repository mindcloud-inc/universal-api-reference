# Datumbox: Educational Detection

Detects educational intent in a document with Datumbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/educational-detection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datumbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/educational-detection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Enter the text to analyze for educational intent."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/educational-detection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "Enter the text to analyze for educational intent."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The clear text to evaluate for educational intent. Example: `Enter the text to analyze for educational intent.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | string | The educational-intent classification label returned for the submitted text. |
| `status` | number | Datumbox success flag for the operation. |

## Native endpoint

Through the native Datumbox API, this operation is `POST /EducationalDetection.json` (base URL `http://api.datumbox.com/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/educational-detection.md) for the provider-specific parameters and requirements.

