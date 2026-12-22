# Ideal Postcodes: Email Validation

Validates an email address in Ideal Postcodes.

```
POST https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/email-validation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ideal Postcodes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/email-validation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "foo@domain.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/email-validation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "foo@domain.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Email address to validate. Default: `foo@domain.com`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tags` | string | no | Comma-separated tags to associate with the validation request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "catchall": true,
      "deliverable": true,
      "disposable": true,
      "free": true,
      "result": "string",
      "role": true,
      "suggestions": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `catchall` | boolean |  |
| `deliverable` | boolean |  |
| `disposable` | boolean |  |
| `free` | boolean |  |
| `result` | string |  |
| `role` | boolean |  |
| `suggestions[]` | string |  |

## Native endpoint

Through the native Ideal Postcodes API, this operation is `GET /emails` (base URL `https://api.ideal-postcodes.co.uk/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/email-validation.md) for the provider-specific parameters and requirements.

