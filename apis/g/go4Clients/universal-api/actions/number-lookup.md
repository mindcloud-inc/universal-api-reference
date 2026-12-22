# Go4Clients: Number Lookup

Retrieves phone number lookup details from Go4Clients.

```
POST https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/number-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Go4Clients `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/number-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneNumber": "573001234501"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/number-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneNumber": "573001234501"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phoneNumber` | string | yes | Phone number including country code. Example: `573001234501`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "mcc": "string",
      "mnc": [
        [
          "string"
        ]
      ],
      "originalNetwork": "string",
      "ported": true,
      "portedMnc": [
        [
          "string"
        ]
      ],
      "portedNetwork": "string",
      "submittedNumber": "string",
      "succeded": true,
      "transactionDetails": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `mcc` | string |  |
| `mnc[]` | array<string> |  |
| `originalNetwork` | string |  |
| `ported` | boolean |  |
| `portedMnc[]` | array<string> |  |
| `portedNetwork` | string |  |
| `submittedNumber` | string |  |
| `succeded` | boolean |  |
| `transactionDetails` | string |  |

## Native endpoint

Through the native Go4Clients API, this operation is `GET /api/lookup/v1.0/{{phoneNumber}}` (base URL `https://cloud.go4clients.com:8580`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/number-lookup.md) for the provider-specific parameters and requirements.

