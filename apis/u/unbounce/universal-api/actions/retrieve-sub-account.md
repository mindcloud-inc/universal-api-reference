# Unbounce: Retrieve Sub Account

Retrieves details for an Unbounce sub-account.

```
POST https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/retrieve-sub-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unbounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/retrieve-sub-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sub_account_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/retrieve-sub-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sub_account_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sub_account_id` | string | yes | Unbounce sub-account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "createdAt": "string",
      "domainsCount": 1,
      "id": "string",
      "metadata": {},
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `createdAt` | string |  |
| `domainsCount` | number |  |
| `id` | string |  |
| `metadata` | object |  |
| `name` | string |  |

## Native endpoint

Through the native Unbounce API, this operation is `GET /sub_accounts/:sub_account_id` (base URL `https://api.unbounce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-sub-account.md) for the provider-specific parameters and requirements.

