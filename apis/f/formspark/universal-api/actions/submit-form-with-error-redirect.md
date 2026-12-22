# Formspark: Submit Form With Error Redirect

Creates a Formspark form submission with success and error redirects.

```
POST https://connect.mindcloud.co/v2/universal/apps/formspark/actions/submit-form-with-error-redirect/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formspark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formspark/actions/submit-form-with-error-redirect/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formspark/actions/submit-form-with-error-redirect/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The Formspark form ID or the special `echo` endpoint for validation. |
| `email` | string | no | Optional email field to include in the submission body. |
| `message` | string | no | Optional message field to include in the submission body. |
| `_redirect` | string | no | Custom success redirect URL. |
| `_error` | string | no | Custom error redirect URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_error": "https://example.com",
      "_redirect": "https://example.com",
      "email": "ava@example.com",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_error` | string | Configured error redirect URL. |
| `_redirect` | string | Configured success redirect URL. |
| `email` | string | Echoed email field. |
| `message` | string | Echoed message field. |

## Native endpoint

Through the native Formspark API, this operation is `POST :formId` (base URL `https://submit-form.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/submit-form-with-error-redirect.md) for the provider-specific parameters and requirements.

