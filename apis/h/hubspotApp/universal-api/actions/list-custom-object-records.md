# HubSpot: List Custom Object Records



```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-custom-object-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-custom-object-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectTypeId": "2-123456"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-custom-object-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectTypeId": "2-123456"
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
| `objectTypeId` | string | yes | The custom object type ID from this HubSpot account, such as 2-123456. Use the object type ID, not its display label or a record ID. Example: `2-123456`. |
| `properties` | string<string> | no | Comma-separated internal property names to include in each record. Include the fields needed by your report. Example: `hs_object_id,hs_createdate`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `propertiesWithHistory` | string<string> | no | Comma-separated internal property names to return with their current and historical values. Example: `hs_lastmodifieddate`. |
| `associations` | string<string> | no | Comma-separated object types whose associated record IDs should be included. Example: `contacts,companies`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "associations": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "properties": {},
      "propertiesWithHistory": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the record is archived. |
| `associations` | object | Associated record IDs grouped by requested object type. Included when requested. |
| `createdAt` | date | Record creation timestamp. |
| `id` | string | HubSpot record ID. |
| `properties` | object | Requested custom object properties. Keys vary with the object type and selected properties. |
| `propertiesWithHistory` | object | Requested property histories, keyed by property name. Included when requested. |
| `updatedAt` | date | Record last-update timestamp. |
| `url` | string | URL of this record in HubSpot. |

## Native endpoint

Through the native HubSpot API, this operation is `GET crm/v3/objects/:objectTypeId` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-custom-object-records.md) for the provider-specific parameters and requirements.

