# Laposta: List Subscribers

Retrieves subscribers from Laposta.

```
POST https://connect.mindcloud.co/v2/universal/apps/laposta/actions/list-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Laposta `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laposta/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/laposta/actions/list-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | The ID of the list whose subscribers to list. |
| `state` | list | no | Optional subscriber state selector. One of: `active`, `cleaned`, `unsubscribed`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "member": {
            "email": "ava@example.com",
            "memberId": "string",
            "signupDate": "string",
            "state": "string"
          }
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
| `data` | array<object> |  |
| `data[].member` | object |  |
| `data[].member.email` | string |  |
| `data[].member.memberId` | string |  |
| `data[].member.signupDate` | string |  |
| `data[].member.state` | string |  |

## Native endpoint

Through the native Laposta API, this operation is `GET /member` (base URL `https://api.laposta.nl/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscribers.md) for the provider-specific parameters and requirements.

