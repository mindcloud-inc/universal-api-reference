# Recreation.gov: List Rec Area Addresses

Retrieves addresses for a recreation area from Recreation.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/list-rec-area-addresses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recreation.gov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/list-rec-area-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/list-rec-area-addresses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes |  |
| `query` | string | no | Filter addresses by city, state, postal code, country code, or street fields. |
| `limit` | number | no | Maximum number of records to return. |
| `offset` | number | no | Number of records to skip before returning results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AddressCountryCode": "string",
      "AddressStateCode": "string",
      "City": "string",
      "LastUpdatedDate": "string",
      "PostalCode": "string",
      "RecAreaAddressID": "string",
      "RecAreaAddressType": "string",
      "RecAreaID": "string",
      "RecAreaStreetAddress1": "string",
      "RecAreaStreetAddress2": "string",
      "RecAreaStreetAddress3": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AddressCountryCode` | string |  |
| `AddressStateCode` | string |  |
| `City` | string |  |
| `LastUpdatedDate` | string |  |
| `PostalCode` | string |  |
| `RecAreaAddressID` | string |  |
| `RecAreaAddressType` | string |  |
| `RecAreaID` | string |  |
| `RecAreaStreetAddress1` | string |  |
| `RecAreaStreetAddress2` | string |  |
| `RecAreaStreetAddress3` | string |  |

## Native endpoint

Through the native Recreation.gov API, this operation is `GET /recareas/{id}/recareaaddresses` (base URL `https://ridb.recreation.gov/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-rec-area-addresses.md) for the provider-specific parameters and requirements.

