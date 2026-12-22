# Routee: Retrieve a list of emails from a mailing list

Retrieves a list of emails from a mailing list in Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-a-list-of-emails-from-a-mailing-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-a-list-of-emails-from-a-mailing-list/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-a-list-of-emails-from-a-mailing-list/run', {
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
| `limit` | number | no | number of entries |
| `offset` | string | no | offset (stating the first record to display) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "status": "string",
      "status_explain": "string",
      "variables": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `status` | string |  |
| `status_explain` | string |  |
| `variables[]` | array<object> |  |
| `variables[].name` | string |  |
| `variables[].type` | string |  |
| `variables[].value` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /:id/emails` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-a-list-of-emails-from-a-mailing-list.md) for the provider-specific parameters and requirements.

