# Openlayer: List Framework Subsection Rules

Retrieves rules for a framework subsection in Openlayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/list-framework-subsection-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Openlayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/list-framework-subsection-rules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "frameworkId": "29e72db4-dd2f-4331-b1c4-d13b5160a404",
    "subsectionId": "fbaad985-d113-4463-9b9a-dde44f119a38"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/list-framework-subsection-rules/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "frameworkId": "29e72db4-dd2f-4331-b1c4-d13b5160a404",
      "subsectionId": "fbaad985-d113-4463-9b9a-dde44f119a38"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `frameworkId` | string | yes | Openlayer framework ID. Default: `29e72db4-dd2f-4331-b1c4-d13b5160a404`. |
| `subsectionId` | string | yes | Openlayer framework subsection ID. Default: `fbaad985-d113-4463-9b9a-dde44f119a38`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_meta": {},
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
| `_meta` | object | Pagination metadata. |
| `items` | array<object> | Framework subsection rules. |

## Native endpoint

Through the native Openlayer API, this operation is `GET /frameworks/:frameworkId/subsections/:subsectionId/rules` (base URL `https://api.openlayer.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-framework-subsection-rules.md) for the provider-specific parameters and requirements.

