# Timetonic: Render Smart Text Field

Retrieves rendered output for a smart text field from Timetonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/render-smart-text-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timetonic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/render-smart-text-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookOwner": "mindcloud",
    "categoryId": "651496",
    "rowId": "147159065",
    "fieldId": "8729253"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/render-smart-text-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookOwner": "mindcloud",
      "categoryId": "651496",
      "rowId": "147159065",
      "fieldId": "8729253"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookOwner` | string | yes | Book owner containing the row. Default: `mindcloud`. Example: `mindcloud`. |
| `categoryId` | string | yes | Category or table identifier. Example: `651496`. |
| `rowId` | string | yes | Row identifier containing the field value. Example: `147159065`. |
| `fieldId` | string | yes | Field identifier to render. Example: `8729253`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Timetonic API returns.

## Native endpoint

Through the native Timetonic API, this operation is `POST` (base URL `https://timetonic.com/live/api.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/render-smart-text-field.md) for the provider-specific parameters and requirements.

