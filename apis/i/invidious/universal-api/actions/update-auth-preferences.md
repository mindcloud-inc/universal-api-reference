# Invidious: Update Auth Preferences



```
POST https://connect.mindcloud.co/v2/universal/apps/invidious/actions/update-auth-preferences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invidious `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invidious/actions/update-auth-preferences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invidious/actions/update-auth-preferences/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `speed` | number | no | Playback speed preference. Example: `1.25`. |
| `volume` | number | no | Volume preference. Example: `80`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoplay": true,
      "darkMode": true,
      "locale": "string",
      "speed": 1,
      "volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoplay` | boolean |  |
| `darkMode` | boolean |  |
| `locale` | string |  |
| `speed` | number |  |
| `volume` | number |  |

## Native endpoint

Through the native Invidious API, this operation is `POST /auth/preferences` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-auth-preferences.md) for the provider-specific parameters and requirements.

