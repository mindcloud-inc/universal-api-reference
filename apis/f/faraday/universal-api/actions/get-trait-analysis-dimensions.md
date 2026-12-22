# Faraday: Get Trait Analysis Dimensions

Retrieves trait analysis dimensions from Faraday.

```
POST https://connect.mindcloud.co/v2/universal/apps/faraday/actions/get-trait-analysis-dimensions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Faraday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/faraday/actions/get-trait-analysis-dimensions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/faraday/actions/get-trait-analysis-dimensions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trait_id` | string | no | Faraday trait ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bins": [
        {}
      ],
      "traitName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bins` | array<object> | Analysis bins. |
| `traitName` | string | Trait name used in the analysis. |

## Native endpoint

Through the native Faraday API, this operation is `GET /traits/:trait_id/analysis/dimensions` (base URL `https://api.faraday.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-trait-analysis-dimensions.md) for the provider-specific parameters and requirements.

