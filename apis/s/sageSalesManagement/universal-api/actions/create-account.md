# Sage Sales Management: Create Account

Creates an account in Sage Sales Management.

```
POST https://connect.mindcloud.co/v2/universal/apps/sageSalesManagement/actions/create-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sage Sales Management `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sageSalesManagement/actions/create-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "salesRepId1": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sageSalesManagement/actions/create-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "salesRepId1": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Account name |
| `salesRepId1` | number | yes | Primary sales representative identifier required by ForceManager when creating an account. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "Message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Created entity ID |
| `Message` | string | Mutation result message |

## Native endpoint

Through the native Sage Sales Management API, this operation is `POST /accounts` (base URL `https://api.forcemanager.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-account.md) for the provider-specific parameters and requirements.

