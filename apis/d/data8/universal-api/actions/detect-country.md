# Data8: Detect Country

Detects a country from contact data in Data8.

```
POST https://connect.mindcloud.co/v2/universal/apps/data8/actions/detect-country/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Data8 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/data8/actions/detect-country/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "request": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/data8/actions/detect-country/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "request": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `request` | object | yes | Structured address and contact data used to detect the country. |
| `options` | object | no | Optional settings that control country detection behavior. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CCTLD": "string",
      "CountryISO": "string",
      "CountryName": "Ava Chen",
      "IDC": "string",
      "Status": {
        "CreditsRemaining": 1,
        "ErrorMessage": "string",
        "Success": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CCTLD` | string |  |
| `CountryISO` | string |  |
| `CountryName` | string |  |
| `IDC` | string |  |
| `Status.CreditsRemaining` | number |  |
| `Status.ErrorMessage` | string |  |
| `Status.Success` | boolean |  |

## Native endpoint

Through the native Data8 API, this operation is `POST /CountryDetection/DetectCountry.json` (base URL `https://webservices.data-8.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-country.md) for the provider-specific parameters and requirements.

