# AccuWeather: Get Language Code By Id

Retrieves a language code from AccuWeather by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-language-code-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-language-code-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "languageID": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-language-code-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "languageID": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `languageID` | string | yes | Required AccuWeather language ID. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | Language code value. |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /translations/v1/languages/id/:languageID` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-language-code-by-id.md) for the provider-specific parameters and requirements.

