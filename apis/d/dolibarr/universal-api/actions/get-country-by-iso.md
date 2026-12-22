# Dolibarr: Get Country By ISO

Retrieves a country from Dolibarr by ISO code.

```
POST https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/get-country-by-iso/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dolibarr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/get-country-by-iso/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "iso": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/get-country-by-iso/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "iso": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `iso` | string | yes | Dolibarr country ISO code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": 1,
      "code": "string",
      "code_iso": "string",
      "eec": "string",
      "favorite": "string",
      "id": 1,
      "label": "string",
      "numeric_code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | number | Active flag. |
| `code` | string | Country alpha-2 code. |
| `code_iso` | string | Country alpha-3 ISO code. |
| `eec` | string | EEC flag. |
| `favorite` | string | Favorite flag. |
| `id` | number | Dolibarr country id. |
| `label` | string | Country label. |
| `numeric_code` | string | Numeric country code. |

## Native endpoint

Through the native Dolibarr API, this operation is `GET /setup/dictionary/countries/byISO/{iso}` (base URL `https://mindcloud-dolibarr-0421.with7.dolicloud.com/api/index.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-country-by-iso.md) for the provider-specific parameters and requirements.

