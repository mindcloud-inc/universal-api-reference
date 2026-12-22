# Paycove: Get Application Status

Retrieves a gateway application status from Paycove.

```
POST https://connect.mindcloud.co/v2/universal/apps/paycove/actions/get-application-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paycove `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paycove/actions/get-application-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uniqueAccountId": "c992329175ebd88509430024bcaba5da"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paycove/actions/get-application-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uniqueAccountId": "c992329175ebd88509430024bcaba5da"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uniqueAccountId` | string | yes | Paycove account unique_id. Example: `c992329175ebd88509430024bcaba5da`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string |  |

## Native endpoint

Through the native Paycove API, this operation is `GET https://paycove.io/gateway-application-status/:unique_account_id` (base URL `https://paycove.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-application-status.md) for the provider-specific parameters and requirements.

