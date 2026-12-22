# LOBSTR.IO: Get Account Details

Retrieves account details from LOBSTR.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-account-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LOBSTR.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountHash": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-account-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountHash": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountHash` | string | yes | The unique identifier (hash) of the account. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountTypeHash": "string",
      "baseurl": "https://example.com",
      "cookies": [
        {}
      ],
      "createdAt": "string",
      "icon": "string",
      "id": "string",
      "lastSynchronizationTime": "string",
      "object": "string",
      "params": {},
      "squids": [
        {}
      ],
      "status": "string",
      "statusCodeDescription": "string",
      "statusCodeInfo": "string",
      "type": "string",
      "updatedAt": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountTypeHash` | string |  |
| `baseurl` | string |  |
| `cookies` | array<object> |  |
| `createdAt` | string |  |
| `icon` | string |  |
| `id` | string |  |
| `lastSynchronizationTime` | string |  |
| `object` | string |  |
| `params` | object |  |
| `squids` | array<object> |  |
| `status` | string |  |
| `statusCodeDescription` | string |  |
| `statusCodeInfo` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |
| `username` | string |  |

## Native endpoint

Through the native LOBSTR.IO API, this operation is `GET /v1/accounts/:account_hash` (base URL `https://api.lobstr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-details.md) for the provider-specific parameters and requirements.

