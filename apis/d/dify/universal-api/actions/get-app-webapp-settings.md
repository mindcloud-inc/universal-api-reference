# Dify: Get App WebApp Settings

Retrieves WebApp settings from Dify.

```
POST https://connect.mindcloud.co/v2/universal/apps/dify/actions/get-app-webapp-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dify/actions/get-app-webapp-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dify/actions/get-app-webapp-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "chatColorTheme": "string",
      "chatColorThemeInverted": true,
      "copyright": "string",
      "customDisclaimer": "string",
      "defaultLanguage": "string",
      "description": "string",
      "icon": "string",
      "iconBackground": "string",
      "iconType": "string",
      "iconUrl": "https://example.com",
      "privacyPolicy": "string",
      "showWorkflowSteps": true,
      "title": "string",
      "useIconAsAnswerIcon": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chatColorTheme` | string |  |
| `chatColorThemeInverted` | boolean |  |
| `copyright` | string |  |
| `customDisclaimer` | string |  |
| `defaultLanguage` | string |  |
| `description` | string |  |
| `icon` | string |  |
| `iconBackground` | string |  |
| `iconType` | string |  |
| `iconUrl` | string |  |
| `privacyPolicy` | string |  |
| `showWorkflowSteps` | boolean |  |
| `title` | string |  |
| `useIconAsAnswerIcon` | boolean |  |

## Native endpoint

Through the native Dify API, this operation is `GET /site` (base URL `https://api.dify.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-app-webapp-settings.md) for the provider-specific parameters and requirements.

