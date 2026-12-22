# SpreadsheetWeb Hub: Delete Tag

Deletes an existing tag from SpreadsheetWeb Hub.

```
POST https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/delete-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SpreadsheetWeb Hub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/delete-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "request.text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/delete-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "request.text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `request` | object | no | Primary request payload. |
| `request.workspaceId` | string | no | SpreadsheetWeb workspace UUID. |
| `request.tagId` | string | no | SpreadsheetWeb tag UUID. |
| `request.text` | string | yes | Tag label text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | boolean |  |

## Native endpoint

Through the native SpreadsheetWeb Hub API, this operation is `POST /tags/delete` (base URL `https://api.spreadsheetweb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-tag.md) for the provider-specific parameters and requirements.

