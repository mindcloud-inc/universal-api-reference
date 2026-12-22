# Routee: Retrieve the countries that are supported by Quiet Hours feature

Retrieves the countries that are supported by quiet hours feature from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-the-countries-that-are-supported-by-quiet-hours-feature/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-the-countries-that-are-supported-by-quiet-hours-feature/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-the-countries-that-are-supported-by-quiet-hours-feature/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language` | string | yes | The language code is ISO 639-1 format (el, en) that will be used to translate the country names. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "isoA3Code": "string",
      "localeName": "Ava Chen",
      "name": "Ava Chen",
      "supported": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `isoA3Code` | string |  |
| `localeName` | string |  |
| `name` | string |  |
| `supported` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /sms/quietHours/countries/:language` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-the-countries-that-are-supported-by-quiet-hours-feature.md) for the provider-specific parameters and requirements.

