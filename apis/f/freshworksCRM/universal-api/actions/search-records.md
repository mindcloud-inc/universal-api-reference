# Freshworks CRM: Search Records

Finds matching records in Freshworks CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/search-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshworks CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/search-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/search-records/run', {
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
| `include` | string | no | Comma-separated models to include (for example: contact,lead,sales_account,deal). |
| `q` | string | no | Text query to search for records. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "avatar": "string",
          "country": "string",
          "email": "ava@example.com",
          "id": "string",
          "mcr_id": 1,
          "name": "Ava Chen",
          "owner": {
            "id": 1,
            "name": "Ava Chen"
          },
          "primary_sales_account_name": "Ava Chen",
          "type": "string",
          "updated_at": "2026-05-07T12:00:00.000Z",
          "website": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].avatar` | string |  |
| `[].country` | string |  |
| `[].email` | string |  |
| `[].id` | string |  |
| `[].mcr_id` | number |  |
| `[].name` | string |  |
| `[].owner.id` | number |  |
| `[].owner.name` | string |  |
| `[].primary_sales_account_name` | string |  |
| `[].type` | string |  |
| `[].updated_at` | date |  |
| `[].website` | string |  |

## Native endpoint

Through the native Freshworks CRM API, this operation is `GET api/search` (base URL `https://{{credentials.bundleAlias}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-records.md) for the provider-specific parameters and requirements.

