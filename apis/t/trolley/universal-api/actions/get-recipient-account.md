# Trolley: Get Recipient Account

Retrieves a recipient payment account from Trolley.

```
POST https://connect.mindcloud.co/v2/universal/apps/trolley/actions/get-recipient-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trolley `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trolley/actions/get-recipient-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "recipientAccountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trolley/actions/get-recipient-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "recipientAccountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `recipientAccountId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": {},
      "ok": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | object |  |
| `ok` | boolean |  |

## Native endpoint

Through the native Trolley API, this operation is `GET /v1/recipients/:id/accounts/:recipientAccountId` (base URL `https://api.trolley.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recipient-account.md) for the provider-specific parameters and requirements.

