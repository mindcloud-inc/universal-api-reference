# Localazy: Update Glossary Term

Updates an existing glossary term in a Localazy project.

```
POST https://connect.mindcloud.co/v2/universal/apps/localazy/actions/update-glossary-term/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Localazy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/localazy/actions/update-glossary-term/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "id": "string",
    "term[]": [
      {}
    ],
    "term[].lang": "string",
    "term[].term": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/localazy/actions/update-glossary-term/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "id": "string",
      "term[]": [{}],
      "term[].lang": "string",
      "term[].term": "string"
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
| `description` | string | no | Glossary term description. |
| `translateTerm` | boolean | no | Whether Localazy should translate the term. |
| `caseSensitive` | boolean | no | Whether the term match is case-sensitive. |
| `exactMatch` | boolean | no | Whether Localazy should match the whole term exactly. |
| `term[]` | array<object> | yes | Source term plus translations. |
| `term[].lang` | string | yes | Language code for the glossary value. |
| `term[].term` | string | yes | Glossary value in the selected language. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | boolean | Whether the glossary term was updated successfully. |

## Native endpoint

Through the native Localazy API, this operation is `PUT /projects/:projectId/glossary/:id` (base URL `https://api.localazy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-glossary-term.md) for the provider-specific parameters and requirements.

