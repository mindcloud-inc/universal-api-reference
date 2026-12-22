# Lara Translate: Create translation memory

Creates a new translation memory in Lara Translate.

```
POST https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/create-translation-memory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lara Translate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/create-translation-memory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/create-translation-memory/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Name of the translation memory to create. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `external_id` | string | no | Optional MyMemory import identifier in the form ext_my_[id]. Example: `ext_my_12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "collaboratorsCount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "externalId": "string",
      "id": "string",
      "isPersonal": true,
      "name": "Ava Chen",
      "ownerId": "string",
      "secret": "string",
      "sharedAt": "2026-05-07T12:00:00.000Z",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `collaboratorsCount` | number |  |
| `createdAt` | date |  |
| `externalId` | string |  |
| `id` | string |  |
| `isPersonal` | boolean |  |
| `name` | string |  |
| `ownerId` | string |  |
| `secret` | string |  |
| `sharedAt` | date |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Lara Translate API, this operation is `POST /` (base URL `https://mcp-v2.laratranslate.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-translation-memory.md) for the provider-specific parameters and requirements.

