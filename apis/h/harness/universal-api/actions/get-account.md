# Harness: Get Account

Retrieves an account from Harness.

```
POST https://connect.mindcloud.co/v2/universal/apps/harness/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harness `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harness/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harness/actions/get-account/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "accountStatus": "string",
      "accountType": "string",
      "cluster": "string",
      "companyName": "Ava Chen",
      "createdAt": 1,
      "defaultExperience": "string",
      "expiryTime": 1,
      "identifier": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountStatus` | string | Harness account status. |
| `accountType` | string | Harness account type. |
| `cluster` | string | Harness cluster. |
| `companyName` | string | Company name for the account. |
| `createdAt` | number | Account creation timestamp in milliseconds. |
| `defaultExperience` | string | Default UI experience. |
| `expiryTime` | number | Trial expiry timestamp in milliseconds. |
| `identifier` | string | Harness account identifier. |
| `name` | string | Harness account name. |

## Native endpoint

Through the native Harness API, this operation is `GET /ng/api/accounts/:accountIdentifier` (base URL `https://app.harness.io/gateway`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

