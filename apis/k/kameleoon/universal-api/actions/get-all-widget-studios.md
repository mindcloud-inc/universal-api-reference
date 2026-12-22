# Kameleoon: Get all widget studios



```
POST https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-widget-studios/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kameleoon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-widget-studios/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-widget-studios/run', {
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
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateModified": "2026-05-07T12:00:00.000Z",
      "defaultLanguageId": "string",
      "elements": [
        "string"
      ],
      "enabled": true,
      "eventActions": [
        "string"
      ],
      "eventConditions": [
        "string"
      ],
      "fonts": [
        {}
      ],
      "id": "string",
      "isLegacy": true,
      "languages": [
        {}
      ],
      "name": "Ava Chen",
      "screens": [
        {}
      ],
      "templateName": "Ava Chen",
      "translation": {},
      "version": 1,
      "widgetId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateCreated` | date |  |
| `dateModified` | date |  |
| `defaultLanguageId` | string |  |
| `elements` | array<string> |  |
| `enabled` | boolean |  |
| `eventActions` | array<string> |  |
| `eventConditions` | array<string> |  |
| `fonts` | array<object> |  |
| `id` | string |  |
| `isLegacy` | boolean |  |
| `languages` | array<object> |  |
| `name` | string |  |
| `screens` | array<object> |  |
| `templateName` | string |  |
| `translation` | object |  |
| `version` | number |  |
| `widgetId` | number |  |

## Native endpoint

Through the native Kameleoon API, this operation is `GET widget-studio` (base URL `https://api.kameleoon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-widget-studios.md) for the provider-specific parameters and requirements.

