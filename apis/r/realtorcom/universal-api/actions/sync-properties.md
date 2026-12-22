# Realtor.com: Sync Properties



```
POST https://connect.mindcloud.co/v2/universal/apps/realtorcom/actions/sync-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Realtor.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realtorcom/actions/sync-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/realtorcom/actions/sync-properties/run', {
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
| `filter` | string | no | Optional OData filter expression. ListHub recommends Sync for ListingKey and ModificationTimestamp comparison. Example: `StandardStatus eq 'Active'`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@odata": {
        "count": 1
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
| `@odata.count` | number | Total number of records matching the Sync request filter. |
| `value` | array<object> | Array of sync records. ListHub documents and runtime confirms each item contains ListingKey and ModificationTimestamp. |

## Native endpoint

Through the native Realtor.com API, this operation is `GET /odata/Sync` (base URL `https://api.listhub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/sync-properties.md) for the provider-specific parameters and requirements.

