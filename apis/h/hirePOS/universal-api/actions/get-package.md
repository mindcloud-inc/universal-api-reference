# HirePOS: Get Package

Finds a package in HirePOS by package code.

```
POST https://connect.mindcloud.co/v2/universal/apps/hirePOS/actions/get-package/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HirePOS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hirePOS/actions/get-package/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "packageCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hirePOS/actions/get-package/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "packageCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `packageCode` | string | yes | Find a package by its exact HirePOS package code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "packageCode": "string",
      "packageDescription": "string",
      "packageItems": [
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
| `id` | number | HirePOS identifier for the package. |
| `packageCode` | string | Exact package code used to retrieve the package. |
| `packageDescription` | string | Description of the package in HirePOS. |
| `packageItems` | array<object> | Package component items returned by HirePOS. |

## Native endpoint

Through the native HirePOS API, this operation is `GET /Packages` (base URL `https://api.hirepos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-package.md) for the provider-specific parameters and requirements.

