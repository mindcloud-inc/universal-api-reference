# Shadify: Verify Takuzu Grid

Retrieves a Takuzu validation result from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-takuzu-grid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-takuzu-grid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "task[]": [
      [
        "1",
        "0",
        "1",
        "0"
      ],
      [
        "1",
        "1",
        "0",
        "0"
      ],
      [
        "0",
        "0",
        "1",
        "1"
      ],
      [
        "0",
        "1",
        "0",
        "1"
      ]
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-takuzu-grid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "task[]": [["1","0","1","0"],["1","1","0","0"],["0","0","1","1"],["0","1","0","1"]]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `task[]` | array<array> | yes | Required Takuzu grid as a square array of 0 and 1 strings. Default: `[["1","0","1","0"],["1","1","0","0"],["0","0","1","1"],["0","1","0","1"]]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isValid": true,
      "message": "string",
      "position": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isValid` | boolean | Whether the Takuzu task is valid. |
| `message` | string | Validation message. |
| `position` | array<string> | Affected rows or columns. |

## Native endpoint

Through the native Shadify API, this operation is `POST /takuzu/verifier` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-takuzu-grid.md) for the provider-specific parameters and requirements.

