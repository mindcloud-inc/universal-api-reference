# Plaud AI: Get Notes



```
POST https://connect.mindcloud.co/v2/universal/apps/plaud/actions/get-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Plaud AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plaud/actions/get-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plaud/actions/get-notes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | list<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataContent": "string",
      "dataErrorCode": 1,
      "dataId": "string",
      "dataLink": "https://example.com",
      "dataPath": "string",
      "dataTabName": "Ava Chen",
      "dataTitle": "string",
      "dataType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataContent` | string |  |
| `dataErrorCode` | number |  |
| `dataId` | string |  |
| `dataLink` | string |  |
| `dataPath` | string |  |
| `dataTabName` | string |  |
| `dataTitle` | string |  |
| `dataType` | string |  |

## Native endpoint

Through the native Plaud AI API, this operation is `POST /mcp` (base URL `https://mcp.plaud.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-notes.md) for the provider-specific parameters and requirements.

