# Wasi: List Clients

Finds clients in Wasi by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/wasi/actions/list-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wasi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wasi/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wasi/actions/list-clients/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `client_origin_id` | number | no | Limit clients by acquisition source. |
| `client_status_id` | number | no | Limit clients by status. |
| `client_type_id` | number | no | Limit clients by client type. |
| `property_id` | number | no | Limit clients to those attached to one property. |
| `search` | string | no | Keyword search for matching clients. |
| `user_id` | number | no | Limit clients by assigned Wasi user. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "birthday": "2026-05-07T12:00:00.000Z",
      "cell_phone": "string",
      "city_label": "string",
      "client_origin_label": "string",
      "client_types": [
        {}
      ],
      "comment": "string",
      "country_label": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "first_name": "Ava",
      "id_city": 1,
      "id_client": 1,
      "id_client_origin": 1,
      "id_client_status": 1,
      "id_country": 1,
      "id_region": 1,
      "id_user": 1,
      "identification": "string",
      "last_name": "Chen",
      "phone": "string",
      "query": "string",
      "reference": "string",
      "region_label": "string",
      "send_information": true,
      "tag": [
        {}
      ],
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Client address. |
| `birthday` | date | Client birthday. |
| `cell_phone` | string | Client mobile phone number. |
| `city_label` | string | City name. |
| `client_origin_label` | string | Client origin label. |
| `client_types` | array<object> | Client type associations. |
| `comment` | string | Client comment. |
| `country_label` | string | Country name. |
| `created_at` | date | Client creation timestamp. |
| `email` | string | Client email address. |
| `first_name` | string | Client first name. |
| `id_city` | number | City identifier. |
| `id_client` | number | Wasi client identifier. |
| `id_client_origin` | number | Client origin identifier. |
| `id_client_status` | number | Client status identifier. |
| `id_country` | number | Country identifier. |
| `id_region` | number | Region identifier. |
| `id_user` | number | Assigned Wasi user identifier. |
| `identification` | string | Client identification number. |
| `last_name` | string | Client last name. |
| `phone` | string | Client phone number. |
| `query` | string | Client search notes from Wasi. |
| `reference` | string | Client reference. |
| `region_label` | string | Region name. |
| `send_information` | boolean | Whether the client accepts information messages. |
| `tag` | array<object> | Client tags. |
| `updated_at` | date | Client update timestamp. |

## Native endpoint

Through the native Wasi API, this operation is `GET /client/search` (base URL `https://api.wasi.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-clients.md) for the provider-specific parameters and requirements.

