# WaiverFile: Get Waiver

Retrieves a waiver from WaiverFile.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/get-waiver/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/get-waiver/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "waiverID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/get-waiver/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "waiverID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `waiverID` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_attachments": [
        {}
      ],
      "_images": [
        {}
      ],
      "_participants": [
        {}
      ],
      "_waiverEvent": {},
      "_waiverForm": {},
      "_WPObjectStatus": 1,
      "me": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_attachments` | array<object> |  |
| `_images` | array<object> |  |
| `_participants` | array<object> |  |
| `_waiverEvent` | object |  |
| `_waiverForm` | object |  |
| `_WPObjectStatus` | number |  |
| `me` | object |  |

## Native endpoint

Through the native WaiverFile API, this operation is `GET /GetWaiver` (base URL `https://api.waiverfile.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-waiver.md) for the provider-specific parameters and requirements.

