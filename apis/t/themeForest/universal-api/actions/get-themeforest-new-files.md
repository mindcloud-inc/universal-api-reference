# Themeforest: Get ThemeForest New Files

Retrieves new marketplace files for a ThemeForest category.

```
POST https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-themeforest-new-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Themeforest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-themeforest-new-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "category": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-themeforest-new-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "category": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | string | yes | ThemeForest category slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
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
| `items` | array<object> | New ThemeForest files for the selected category. |

## Native endpoint

Through the native Themeforest API, this operation is `GET /v1/market/new-files::site,:category.json` (base URL `https://api.envato.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-themeforest-new-files.md) for the provider-specific parameters and requirements.

