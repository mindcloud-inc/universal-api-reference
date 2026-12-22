# Routee: Retrieve a list of mailing lists

Retrieves a list of mailing lists from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-a-list-of-mailing-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-a-list-of-mailing-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-a-list-of-mailing-lists/run', {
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
| `limit` | number | no | the number of records |
| `offset` | string | no | offset (first record to be displayed) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_email_qty": "ava@example.com",
      "all_email_qty": "ava@example.com",
      "creationdate": "string",
      "id": "string",
      "inactive_email_qty": "ava@example.com",
      "name": "Ava Chen",
      "status": "string",
      "status_explain": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_email_qty` | string |  |
| `all_email_qty` | string |  |
| `creationdate` | string |  |
| `id` | string |  |
| `inactive_email_qty` | string |  |
| `name` | string |  |
| `status` | string |  |
| `status_explain` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /addressbooks` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-a-list-of-mailing-lists.md) for the provider-specific parameters and requirements.

