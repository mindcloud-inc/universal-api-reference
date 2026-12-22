# Recreation.gov: Update Rec Area Address

Updates a recreation area address in Recreation.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/update-rec-area-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recreation.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/update-rec-area-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "addressId": 1,
    "stateCode": "string",
    "countryCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/update-rec-area-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "addressId": 1,
      "stateCode": "string",
      "countryCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes |  |
| `type` | string | no |  |
| `address1` | string | no |  |
| `addressId` | number | yes |  |
| `address2` | string | no |  |
| `address3` | string | no |  |
| `city` | string | no |  |
| `postalCode` | string | no |  |
| `stateCode` | string | yes |  |
| `countryCode` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "MESSAGE": "string",
      "STATUSCODE": 1,
      "SUCCESS": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `MESSAGE` | string |  |
| `STATUSCODE` | number |  |
| `SUCCESS` | boolean |  |

## Native endpoint

Through the native Recreation.gov API, this operation is `PUT /recareas/{id}/recareaaddresses/{addressId}` (base URL `https://ridb.recreation.gov/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-rec-area-address.md) for the provider-specific parameters and requirements.

