# Canva: Get Design Export Formats

Retrieves export formats for a Canva design.

```
POST https://connect.mindcloud.co/v2/universal/apps/canva/actions/get-design-export-formats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Canva `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/canva/actions/get-design-export-formats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "designId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/canva/actions/get-design-export-formats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "designId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `designId` | string | yes | The Canva design ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "gif": {},
      "jpg": {},
      "mp4": {},
      "pdf": {},
      "png": {},
      "pptx": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `gif` | object |  |
| `jpg` | object |  |
| `mp4` | object |  |
| `pdf` | object |  |
| `png` | object |  |
| `pptx` | object |  |

## Native endpoint

Through the native Canva API, this operation is `GET /v1/designs/:designId/export-formats` (base URL `https://api.canva.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-design-export-formats.md) for the provider-specific parameters and requirements.

