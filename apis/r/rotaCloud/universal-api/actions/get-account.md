# RotaCloud: Get Account



```
POST https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RotaCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/get-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The account identifier to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billing_term": "string",
      "billing_type": "string",
      "created": "string",
      "expired": true,
      "features_disabled": [
        "string"
      ],
      "id": 1,
      "industry": 1,
      "level": "string",
      "name": "Ava Chen",
      "owner": 1,
      "permissions": [
        "string"
      ],
      "services": [
        {}
      ],
      "setup_steps": [
        {}
      ],
      "suspended": true,
      "timezone": 1,
      "total_employees": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billing_term` | string |  |
| `billing_type` | string |  |
| `created` | string |  |
| `expired` | boolean |  |
| `features_disabled` | array<string> |  |
| `id` | number |  |
| `industry` | number |  |
| `level` | string |  |
| `name` | string |  |
| `owner` | number |  |
| `permissions` | array<string> |  |
| `services` | array<object> |  |
| `setup_steps` | array<object> |  |
| `suspended` | boolean |  |
| `timezone` | number |  |
| `total_employees` | number |  |

## Native endpoint

Through the native RotaCloud API, this operation is `GET /v1/accounts/:id` (base URL `https://api.rotacloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

