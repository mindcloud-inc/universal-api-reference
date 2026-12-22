# Syntage: Get Tax Compliance Check

Retrieves a tax compliance check from Syntage.

```
POST https://connect.mindcloud.co/v2/universal/apps/syntage/actions/get-tax-compliance-check/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Syntage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syntage/actions/get-tax-compliance-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/syntage/actions/get-tax-compliance-check/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The tax compliance check identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@id": "string",
      "@type": "string",
      "checkedAt": "string",
      "createdAt": "string",
      "file": {},
      "id": "string",
      "internalIdentifier": "string",
      "result": "string",
      "taxpayer": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@id` | string |  |
| `@type` | string |  |
| `checkedAt` | string |  |
| `createdAt` | string |  |
| `file` | object |  |
| `id` | string |  |
| `internalIdentifier` | string |  |
| `result` | string |  |
| `taxpayer` | object |  |

## Native endpoint

Through the native Syntage API, this operation is `GET /tax-compliance-checks/:id` (base URL `https://api.sandbox.syntage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tax-compliance-check.md) for the provider-specific parameters and requirements.

