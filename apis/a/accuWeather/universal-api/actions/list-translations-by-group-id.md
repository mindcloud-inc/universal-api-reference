# AccuWeather: List Translations By Group Id

Lists translations in AccuWeather for a group.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/list-translations-by-group-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/list-translations-by-group-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupID": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/list-translations-by-group-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupID": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupID` | string | yes | Required translation group ID. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Description": "string",
      "LanguageCode": "string",
      "Text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Description` | string |  |
| `LanguageCode` | string |  |
| `Text` | string |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /translations/v1/groups/:groupID` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-translations-by-group-id.md) for the provider-specific parameters and requirements.

