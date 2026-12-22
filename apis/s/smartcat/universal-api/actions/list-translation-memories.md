# Smartcat: List Translation Memories

Retrieves translation memories from the current Smartcat account.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/list-translation-memories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/list-translation-memories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchSize": "50"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/list-translation-memories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchSize": "50"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchSize` | number | yes | Number of translation memories to return Example: `50`. |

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
| `accountId` | string |  |
| `createdDate` | date |  |
| `description` | string |  |
| `id` | string |  |
| `isAutomaticallyCreated` | boolean |  |
| `name` | string |  |
| `sourceLanguage` | string |  |
| `targetLanguages` | array<string> |  |
| `unitCountByLanguageId` | object |  |

## Native endpoint

Through the native Smartcat API, this operation is `GET /api/integration/v1/translationmemory` (base URL `https://smartcat.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-translation-memories.md) for the provider-specific parameters and requirements.

