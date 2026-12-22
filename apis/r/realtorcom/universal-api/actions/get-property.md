# Realtor.com: Get Property



```
POST https://connect.mindcloud.co/v2/universal/apps/realtorcom/actions/get-property/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Realtor.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realtorcom/actions/get-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listingKey": "3yd-FAKE-1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/realtorcom/actions/get-property/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listingKey": "3yd-FAKE-1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listingKey` | string | yes | Unique ListHub ListingKey, for example 3yd-FAKE-1. Example: `3yd-FAKE-1`. |
| `select` | string | no | Comma-separated RESO field names to return for the listing. Example: `ListingKey,StandardStatus,ListPrice`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@odata": {
        "context": "string",
        "id": "string"
      },
      "ListingId": "string",
      "ListingKey": "string",
      "ListPrice": 1,
      "ModificationTimestamp": "string",
      "PropertySubType": "string",
      "PropertyType": "string",
      "StandardStatus": "string",
      "UnparsedAddress": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@odata.context` | string | OData context URL for the single Property response. |
| `@odata.id` | string | OData entity self-link for the property record. |
| `ListingId` | string | Listing identifier from the source feed. |
| `ListingKey` | string | Unique ListHub listing key used as the primary identifier. |
| `ListPrice` | number | Listing price. |
| `ModificationTimestamp` | string | Last modification timestamp for the property record. |
| `PropertySubType` | string | Property subtype. |
| `PropertyType` | string | High-level property type. |
| `StandardStatus` | string | Standard listing status. |
| `UnparsedAddress` | string | Display address when available from the feed. |

## Native endpoint

Through the native Realtor.com API, this operation is `GET /odata/Property('{{listingKey}}')` (base URL `https://api.listhub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-property.md) for the provider-specific parameters and requirements.

