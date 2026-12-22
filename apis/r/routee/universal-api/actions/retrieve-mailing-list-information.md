# Routee: Retrieve mailing list information

Retrieves mailing list information from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-mailing-list-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-mailing-list-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-mailing-list-information/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | List ID |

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

Through the native Routee API, this operation is `GET /addressbooks/:id` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-mailing-list-information.md) for the provider-specific parameters and requirements.

