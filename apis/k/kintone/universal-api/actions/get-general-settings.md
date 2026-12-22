# Kintone: Get General Settings

Retrieves general app settings from Kintone.

```
POST https://connect.mindcloud.co/v2/universal/apps/kintone/actions/get-general-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kintone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kintone/actions/get-general-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kintone/actions/get-general-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | number | yes | The Kintone app ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language` | string | no | Optional language code used for localized settings. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "enableBulkDeletion": true,
      "enableComments": true,
      "enableDuplicateRecord": true,
      "enableInlineRecordEditing": true,
      "enableThumbnails": true,
      "firstMonthOfFiscalYear": 1,
      "icon": {},
      "name": "Ava Chen",
      "numberPrecision": 1,
      "revision": "string",
      "theme": {},
      "titleField": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `enableBulkDeletion` | boolean |  |
| `enableComments` | boolean |  |
| `enableDuplicateRecord` | boolean |  |
| `enableInlineRecordEditing` | boolean |  |
| `enableThumbnails` | boolean |  |
| `firstMonthOfFiscalYear` | number |  |
| `icon` | object |  |
| `name` | string |  |
| `numberPrecision` | number |  |
| `revision` | string |  |
| `theme` | object |  |
| `titleField` | string |  |

## Native endpoint

Through the native Kintone API, this operation is `GET /app/settings.json` (base URL `{{credentials.baseUrl}}/k/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-general-settings.md) for the provider-specific parameters and requirements.

