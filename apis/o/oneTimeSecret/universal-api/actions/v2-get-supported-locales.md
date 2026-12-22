# One-Time Secret: Get Supported Locales

Retrieves supported locales from One-Time Secret.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneTimeSecret/actions/v2-get-supported-locales/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a One-Time Secret `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneTimeSecret/actions/v2-get-supported-locales/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneTimeSecret/actions/v2-get-supported-locales/run', {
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
      "default_locale": "string",
      "locale": "string",
      "locales": [
        "string"
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `default_locale` | string | Default locale identifier. |
| `locale` | string | Locale used for the response. |
| `locales` | array<string> | Supported locale identifiers. |
| `success` | boolean | Whether the locale request succeeded. |

## Native endpoint

Through the native One-Time Secret API, this operation is `GET /api/v2/supported-locales` (base URL `https://us.onetimesecret.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/v2-get-supported-locales.md) for the provider-specific parameters and requirements.

