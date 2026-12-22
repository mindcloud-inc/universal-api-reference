# Kameleoon: Get all widget templates



```
POST https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-widget-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kameleoon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-widget-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paramsIo": "page=1, perPage=20"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-widget-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paramsIo": "page=1, perPage=20"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paramsIo` | string | yes | Required query object documented by Kameleoon for list endpoints. Example: `page=1, perPage=20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "config": "string",
      "cssCode": "string",
      "dateActivated": "2026-05-07T12:00:00.000Z",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateModified": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "htmlCode": "string",
      "id": 1,
      "isCustomTemplate": true,
      "name": "Ava Chen",
      "siteId": 1,
      "status": "string",
      "tags": [
        "string"
      ],
      "templateCssCode": "string",
      "templateHtmlCode": "string",
      "templateJavaScriptCode": "string",
      "themeId": 1,
      "type": "string",
      "url": "https://example.com",
      "useCustomData": true,
      "widgetEditorTemplate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `config` | string |  |
| `cssCode` | string |  |
| `dateActivated` | date |  |
| `dateCreated` | date |  |
| `dateModified` | date |  |
| `description` | string |  |
| `htmlCode` | string |  |
| `id` | number |  |
| `isCustomTemplate` | boolean |  |
| `name` | string |  |
| `siteId` | number |  |
| `status` | string |  |
| `tags` | array<string> |  |
| `templateCssCode` | string |  |
| `templateHtmlCode` | string |  |
| `templateJavaScriptCode` | string |  |
| `themeId` | number |  |
| `type` | string |  |
| `url` | string |  |
| `useCustomData` | boolean |  |
| `widgetEditorTemplate` | string |  |

## Native endpoint

Through the native Kameleoon API, this operation is `GET templates` (base URL `https://api.kameleoon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-widget-templates.md) for the provider-specific parameters and requirements.

