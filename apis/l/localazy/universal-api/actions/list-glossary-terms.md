# Localazy: List Glossary Terms

Retrieves glossary terms from a Localazy project.

```
POST https://connect.mindcloud.co/v2/universal/apps/localazy/actions/list-glossary-terms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Localazy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/localazy/actions/list-glossary-terms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/localazy/actions/list-glossary-terms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "glossaries": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `glossaries` | array<object> | Glossary terms configured for the project. |

## Native endpoint

Through the native Localazy API, this operation is `GET /projects/:projectId/glossary` (base URL `https://api.localazy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-glossary-terms.md) for the provider-specific parameters and requirements.

