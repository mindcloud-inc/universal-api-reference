# SimpleLocalize: Get Translation Key Details

Retrieves translation key details from SimpleLocalize.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/get-translation-key-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SimpleLocalize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/get-translation-key-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/get-translation-key-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes |  |
| `namespace` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "charactersLimit": 1,
      "codeDescription": "string",
      "createdAt": "string",
      "createdSource": "string",
      "description": "string",
      "key": "string",
      "lastSeenAt": "string",
      "lastSeenSource": "string",
      "namespace": "Ava Chen",
      "tags": [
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
| `charactersLimit` | number |  |
| `codeDescription` | string |  |
| `createdAt` | string |  |
| `createdSource` | string |  |
| `description` | string |  |
| `key` | string |  |
| `lastSeenAt` | string |  |
| `lastSeenSource` | string |  |
| `namespace` | string |  |
| `tags` | array<object> |  |

## Native endpoint

Through the native SimpleLocalize API, this operation is `GET /api/v1/translation-keys/details` (base URL `https://api.simplelocalize.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-translation-key-details.md) for the provider-specific parameters and requirements.

