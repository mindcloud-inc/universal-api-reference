# Smartcat: Get Translation Memory

Retrieves translation memory details from Smartcat.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-translation-memory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-translation-memory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tmId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-translation-memory/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tmId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tmId` | string | yes | Smartcat translation memory ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "isAutomaticallyCreated": true,
      "name": "Ava Chen",
      "sourceLanguage": "string",
      "targetLanguages": [
        "string"
      ],
      "unitCountByLanguageId": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | Owning Smartcat account ID |
| `createdDate` | date | Translation memory creation timestamp |
| `description` | string | Translation memory description |
| `id` | string | Translation memory ID |
| `isAutomaticallyCreated` | boolean | Whether Smartcat created the TM automatically |
| `name` | string | Translation memory name |
| `sourceLanguage` | string | Source language code |
| `targetLanguages` | array<string> | Configured target language codes |
| `unitCountByLanguageId` | object | Unit counts by target language identifier |

## Native endpoint

Through the native Smartcat API, this operation is `GET /api/integration/v1/translationmemory/:tmId` (base URL `https://smartcat.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-translation-memory.md) for the provider-specific parameters and requirements.

