# White Swan: List Referred Clients

Retrieves referred clients from White Swan.

```
POST https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/list-referred-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a White Swan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/list-referred-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/list-referred-clients/run', {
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
| `clientEmail` | string | no | Optionally return one referred client by email. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "associated_plan_ids": [
        "string"
      ],
      "associated_request_ids": [
        "string"
      ],
      "email": "ava@example.com",
      "name": "Ava Chen",
      "referrer": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `associated_plan_ids` | array<string> |  |
| `associated_request_ids` | array<string> |  |
| `email` | string |  |
| `name` | string |  |
| `referrer` | string |  |

## Native endpoint

Through the native White Swan API, this operation is `POST /client` (base URL `https://app.whiteswan.io/api/1.1/wf`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-referred-clients.md) for the provider-specific parameters and requirements.

