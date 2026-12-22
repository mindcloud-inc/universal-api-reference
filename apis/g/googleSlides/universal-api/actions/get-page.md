# Google Slides: Get Page

Retrieves a presentation page from Google Slides.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/get-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Slides `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/get-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "presentationId": "string",
    "pageObjectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/get-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "presentationId": "string",
      "pageObjectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `presentationId` | list<string> | yes | The ID of the presentation. |
| `pageObjectId` | string | yes | The object ID of the page to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "objectId": "string",
      "pageElements": [
        {}
      ],
      "pageProperties": {},
      "revisionId": "string",
      "slideProperties": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `objectId` | string | The object ID of the page. |
| `pageElements` | array<object> | The elements contained on the page. |
| `pageProperties` | object | The page-level properties. |
| `revisionId` | string | The revision ID for the page. |
| `slideProperties` | object | The slide-level properties for the page. |

## Native endpoint

Through the native Google Slides API, this operation is `GET /v1/presentations/:presentationId/pages/:pageObjectId` (base URL `https://slides.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page.md) for the provider-specific parameters and requirements.

