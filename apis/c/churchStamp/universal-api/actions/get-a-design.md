# ChurchStamp: Get a Design

Retrieves design details from ChurchStamp by design ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-a-design/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChurchStamp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-a-design/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "designId": "1731529343422x700557600439664600"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-a-design/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "designId": "1731529343422x700557600439664600"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `designId` | string | yes | Unique identifier for the design. Example: `1731529343422x700557600439664600`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "Approved": true,
      "Image_Generated": true,
      "mail_id": "string",
      "Name": "Ava Chen",
      "Pdf_Generated": true,
      "Size": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `Approved` | boolean |  |
| `Image_Generated` | boolean |  |
| `mail_id` | string |  |
| `Name` | string |  |
| `Pdf_Generated` | boolean |  |
| `Size` | string |  |

## Native endpoint

Through the native ChurchStamp API, this operation is `GET /get-a-design` (base URL `https://v2.churchstamp.com/api/1.1/wf`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-design.md) for the provider-specific parameters and requirements.

