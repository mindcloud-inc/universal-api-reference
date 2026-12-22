# Appwrite: Get user locale

Retrieves the user locale from Appwrite.

```
POST https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/locale-get/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/locale-get/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/locale-get/run', {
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
      "continent": "string",
      "continentCode": "string",
      "country": "string",
      "countryCode": "string",
      "currency": "string",
      "eu": true,
      "ip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `continent` | string | Continent name. This field support localization. |
| `continentCode` | string | Continent code. A two character continent code "AF" for Africa, "AN" for Antarctica, "AS" for Asia, "EU" for Europe, "NA" for North America, "OC" for Oceania, and "SA" for South America. |
| `country` | string | Country name. This field support localization. |
| `countryCode` | string | Country code in [ISO 3166-1](http://en.wikipedia.org/wiki/ISO_3166-1) two-character format |
| `currency` | string | Currency code in [ISO 4217-1](http://en.wikipedia.org/wiki/ISO_4217) three-character format |
| `eu` | boolean | True if country is part of the European Union. |
| `ip` | string | User IP address. |

## Native endpoint

Through the native Appwrite API, this operation is `GET /locale` (base URL `https://cloud.appwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/locale-get.md) for the provider-specific parameters and requirements.

