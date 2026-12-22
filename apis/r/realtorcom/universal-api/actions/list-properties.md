# Realtor.com: List Properties



```
POST https://connect.mindcloud.co/v2/universal/apps/realtorcom/actions/list-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Realtor.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realtorcom/actions/list-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/realtorcom/actions/list-properties/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Optional OData filter expression. ListHub documents supported fields including PropertyType, ListingId, ModificationTimestamp, StandardStatus, SourceSystemID, PostalCode, Country, ListingKey, ListPrice, PropertySubType, StateOrProvince, and TransactionType. Example: `StandardStatus eq 'Active'`. |
| `select` | string | no | Comma-separated RESO field names to return, for example ListingKey,StandardStatus,ListPrice. Example: `ListingKey,StandardStatus,ListPrice`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderby` | string | no | Optional OData order expression. ListHub documents ordering on ListingKey and ModificationTimestamp only. Example: `ListingKey asc`. |
| `count` | boolean | no | Set true to request an @odata.count value when supported for the query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@odata": {
        "context": "string",
        "count": 1,
        "nextLink": "https://example.com"
      },
      "value": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@odata.context` | string | OData context URL for the property collection response. |
| `@odata.count` | number | Total matching property count when $count=true is requested. |
| `@odata.nextLink` | string | OData URL for the next page when more property records are available. |
| `value` | array<object> | Array of Property records returned by ListHub. Fields depend on $select and include ListingKey, ListingId, PropertyType, PropertySubType, StandardStatus, ListPrice, UnparsedAddress, and ModificationTimestamp in the verified projection. |

## Native endpoint

Through the native Realtor.com API, this operation is `GET /odata/Property` (base URL `https://api.listhub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-properties.md) for the provider-specific parameters and requirements.

