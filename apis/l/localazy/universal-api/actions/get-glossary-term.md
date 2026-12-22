# Localazy: Get Glossary Term

Retrieves a glossary term from a Localazy project.

```
POST https://connect.mindcloud.co/v2/universal/apps/localazy/actions/get-glossary-term/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Localazy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/localazy/actions/get-glossary-term/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/localazy/actions/get-glossary-term/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Localazy project id or slug. |
| `id` | string | yes | Glossary term identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "caseSensitive": true,
      "description": "string",
      "exactMatch": true,
      "id": "string",
      "term": [
        {}
      ],
      "translateTerm": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `caseSensitive` | boolean | Whether matching is case-sensitive. |
| `description` | string | Optional glossary description. |
| `exactMatch` | boolean | Whether only exact matches should trigger the glossary entry. |
| `id` | string | Unique glossary term identifier. |
| `term` | array<object> | Localized term variants keyed by language. |
| `translateTerm` | boolean | Whether Localazy may translate the term automatically. |

## Native endpoint

Through the native Localazy API, this operation is `GET /projects/:projectId/glossary/:id` (base URL `https://api.localazy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-glossary-term.md) for the provider-specific parameters and requirements.

