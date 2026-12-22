# Quantum Digital: Update Password



```
POST https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/update-password/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quantum Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/update-password/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "currentPassword": "string",
    "newPassword": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/update-password/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "currentPassword": "string",
      "newPassword": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currentPassword` | string | yes |  |
| `newPassword` | string | yes |  |
| `passwordHint` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorField": "string",
      "errorMsg": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorField` | string | Field associated with a validation error. |
| `errorMsg` | string | Error message returned by the provider. |
| `success` | boolean | Whether the password was updated successfully. |

## Native endpoint

Through the native Quantum Digital API, this operation is `PUT /devplatform/accounts/:dashboardAccountId/password` (base URL `https://api.quantumdigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-password.md) for the provider-specific parameters and requirements.

