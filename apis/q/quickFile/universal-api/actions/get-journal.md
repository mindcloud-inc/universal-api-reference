# QuickFile: Get Journal



```
POST https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/get-journal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/get-journal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "journalReference": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/get-journal/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "journalReference": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `journalReference` | string | yes | The QuickFile journal reference to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "journalDate": "2026-05-07T12:00:00.000Z",
      "journalReference": "string",
      "totalAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Journal description. |
| `journalDate` | date | Journal posting date. |
| `journalReference` | string | QuickFile journal reference. |
| `totalAmount` | number | Journal total amount. |

## Native endpoint

Through the native QuickFile API, this operation is `POST /journal/get` (base URL `https://api.quickfile.co.uk/1_2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-journal.md) for the provider-specific parameters and requirements.

