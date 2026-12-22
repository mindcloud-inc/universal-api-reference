# AccuWeather: List Supported Languages

Lists the supported languages in AccuWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/list-supported-languages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/list-supported-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/list-supported-languages/run', {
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
      "DisplayName": "Ava Chen",
      "ID": 1,
      "ISO": "string",
      "LanguageType": 1,
      "LocalizedName": "Ava Chen",
      "MicroSoftCode": "string",
      "MicroSoftName": "Ava Chen",
      "Name": "Ava Chen",
      "TimeStamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `DisplayName` | string | Display name for the language. |
| `ID` | number | Numeric AccuWeather language identifier. |
| `ISO` | string | AccuWeather language code. |
| `LanguageType` | number | AccuWeather language type identifier. |
| `LocalizedName` | string | Localized display name. |
| `MicroSoftCode` | string | Microsoft language code. |
| `MicroSoftName` | string | Microsoft language display name. |
| `Name` | string | Canonical language name token. |
| `TimeStamp` | string | Timestamp for the language definition. |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /translations/v1/languages` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supported-languages.md) for the provider-specific parameters and requirements.

