# Greip - Fraud Prevention: Delete User Data

Deletes stored user data from Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/delete-user-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/delete-user-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/delete-user-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `value` | string | yes | The user identifier value whose related data should be deleted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emails": 1,
      "ibans": 1,
      "ips": 1,
      "phone_numbers": 1,
      "profanity_data": 1,
      "transaction_data": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emails` | number |  |
| `ibans` | number |  |
| `ips` | number |  |
| `phone_numbers` | number |  |
| `profanity_data` | number |  |
| `transaction_data` | number |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `DELETE /account/users/delete` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-user-data.md) for the provider-specific parameters and requirements.

