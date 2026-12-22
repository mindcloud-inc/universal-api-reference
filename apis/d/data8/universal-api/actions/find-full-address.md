# Data8: Find Full Address

Finds full address details in Data8 by town or street.

```
POST https://connect.mindcloud.co/v2/universal/apps/data8/actions/find-full-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Data8 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/data8/actions/find-full-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "licence": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/data8/actions/find-full-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "licence": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `licence` | string | yes | The licence type under which you are accessing the service. |
| `town` | string | no | The name of the locality to search in. |
| `street` | string | no | The name of the street to search in. |
| `building` | string | no | The name or number of the address to search for. |
| `options` | object | no | Optional settings that control address retrieval behavior. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ResultCount": 1,
      "Results": [
        {
          "Address": {
            "Lines": [
              "string"
            ]
          },
          "RawAddress": {
            "AddressKey": 1,
            "Location": {
              "Latitude": 1,
              "Longitude": 1
            },
            "Organisation": "string",
            "Postcode": "string"
          }
        }
      ],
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
| `ResultCount` | number |  |
| `Results[].Address.Lines[]` | string |  |
| `Results[].RawAddress.AddressKey` | number |  |
| `Results[].RawAddress.Location.Latitude` | number |  |
| `Results[].RawAddress.Location.Longitude` | number |  |
| `Results[].RawAddress.Organisation` | string |  |
| `Results[].RawAddress.Postcode` | string |  |
| `Status.CreditsRemaining` | number |  |
| `Status.ErrorMessage` | string |  |
| `Status.Success` | boolean |  |

## Native endpoint

Through the native Data8 API, this operation is `POST /AddressCapture/FindFullAddress.json` (base URL `https://webservices.data-8.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-full-address.md) for the provider-specific parameters and requirements.

