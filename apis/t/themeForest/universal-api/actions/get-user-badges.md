# Themeforest: Get User Badges

Retrieves badges for an Envato user.

```
POST https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-user-badges/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Themeforest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-user-badges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-user-badges/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | Envato username. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "badges": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `badges` | array<object> | Envato user badges. |

## Native endpoint

Through the native Themeforest API, this operation is `GET /v1/market/user-badges::username.json` (base URL `https://api.envato.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-badges.md) for the provider-specific parameters and requirements.

