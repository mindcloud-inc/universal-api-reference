# Tisane Labs: List Inflected Forms

Retrieves inflected forms from Tisane Labs.

```
POST https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/list-inflected-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tisane Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/list-inflected-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language": "en",
    "lexeme": "12345",
    "family": "67890"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/list-inflected-forms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language": "en",
      "lexeme": "12345",
      "family": "67890"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language` | string | yes | Code of a language in Tisane, for example en. Example: `en`. |
| `lexeme` | string | yes | ID of the lexeme to inspect. Example: `12345`. |
| `family` | string | yes | ID of the family to inspect. Example: `67890`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "features": [
        {}
      ],
      "isLemma": true,
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `features` | array<object> | Feature index/value pairs for the inflected form. |
| `isLemma` | boolean | Whether the form is the lemma. |
| `text` | string | Inflected form text. |

## Native endpoint

Through the native Tisane Labs API, this operation is `GET /lm/inflections` (base URL `https://api.tisane.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-inflected-forms.md) for the provider-specific parameters and requirements.

