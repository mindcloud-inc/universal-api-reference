# Testlify: List Coding Languages

Retrieves available coding languages from Testlify.

```
POST https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-coding-languages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testlify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-coding-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-coding-languages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Search text for coding languages. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "image": "string",
      "isSelected": true,
      "languageHighlightName": "Ava Chen",
      "languageId": 1,
      "name": "Ava Chen",
      "type": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `image` | string |  |
| `isSelected` | boolean |  |
| `languageHighlightName` | string |  |
| `languageId` | number |  |
| `name` | string |  |
| `type` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Testlify API, this operation is `GET /v1/assessment/coding/language` (base URL `https://api.testlify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-coding-languages.md) for the provider-specific parameters and requirements.

