# Pirsonal: List Templates

Retrieves templates from your Pirsonal account.

```
POST https://connect.mindcloud.co/v2/universal/apps/pirsonal/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pirsonal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pirsonal/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pirsonal/actions/list-templates/run', {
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
      "analytics": {},
      "date": "string",
      "description": "string",
      "id": "string",
      "inputMedias": [
        {}
      ],
      "inputScripts": [
        "string"
      ],
      "name": "Ava Chen",
      "outProfiles": [
        "string"
      ],
      "secret": "string",
      "status": "string",
      "template_type": "string",
      "videoInputs": {},
      "videoOutput": {},
      "videosCSV": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `analytics` | object | Template analytics. |
| `date` | string | Template creation date. |
| `description` | string | Template description. |
| `id` | string | Template ID. |
| `inputMedias` | array<object> | Template input media definitions. |
| `inputScripts` | array<string> | Template input scripts. |
| `name` | string | Template name. |
| `outProfiles` | array<string> | Output profile names. |
| `secret` | string | Template secret. |
| `status` | string | Template status. |
| `template_type` | string | Template type. |
| `videoInputs` | object | Template video input counts. |
| `videoOutput` | object | Template video output settings. |
| `videosCSV` | number | Template CSV video count. |

## Native endpoint

Through the native Pirsonal API, this operation is `POST /api` (base URL `https://app.pirsonal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

