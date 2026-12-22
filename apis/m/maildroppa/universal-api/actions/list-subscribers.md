# Maildroppa: List Subscribers

Retrieves subscribers from Maildroppa with pagination.

```
POST https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/list-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildroppa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/list-subscribers/run', {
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
| `pageNumber` | number | no | Page number. |
| `pageSize` | number | no | Number of items per page. |
| `query` | string | no | Free-text search query. |
| `status` | string | no | Subscriber status filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "gdprAgreement": "string",
          "id": "string",
          "registeredAt": "string",
          "subscriberStatus": "string",
          "tags": [
            "string"
          ],
          "values": [
            {}
          ]
        }
      ],
      "pageNumber": 1,
      "pageSize": 1,
      "totalItems": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].gdprAgreement` | string | Text of GDPR agreement if applicable. |
| `items[].id` | string | Unique identifier of the subscriber. |
| `items[].registeredAt` | string | Registration date/time of the subscriber. |
| `items[].subscriberStatus` | string | Subscriber's status. |
| `items[].tags` | array<string> | List of tag identifiers associated with the subscriber. |
| `items[].values` | array<object> | List of custom fields for the subscriber. |
| `pageNumber` | number | Which page is this (1-based index)? |
| `pageSize` | number | Number of items per page. |
| `totalItems` | number | Total number of items matching the query. |
| `totalPages` | number | Total number of pages based on page size. |

## Native endpoint

Through the native Maildroppa API, this operation is `GET /subscribers` (base URL `https://api.maildroppa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscribers.md) for the provider-specific parameters and requirements.

