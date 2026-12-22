# Typeform: Update Form Translation



```
POST https://connect.mindcloud.co/v2/universal/apps/typeform/actions/update-form-translation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typeform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeform/actions/update-form-translation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "language": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeform/actions/update-form-translation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "language": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no | Translated fields payload. |
| `formId` | string | yes | Typeform form identifier. |
| `language` | string | yes | Language code. |
| `messages` | string | no | Translated messages payload. |
| `thankyouScreens` | string | no | Translated thank-you screens payload. |
| `welcomeScreens` | string | no | Translated welcome screens payload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | Empty response body returned when the form translation is updated successfully. |

## Native endpoint

Through the native Typeform API, this operation is `PUT /forms/:formId/translations/:language` (base URL `https://api.typeform.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-form-translation.md) for the provider-specific parameters and requirements.

