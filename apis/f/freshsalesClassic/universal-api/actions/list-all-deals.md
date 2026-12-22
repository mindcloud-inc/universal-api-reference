# Freshsales Classic: List All Deals

Retrieves deals from a Freshsales Classic view.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-deals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshsales Classic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-deals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "viewId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-deals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "viewId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number to return for the selected deal view. |
| `viewId` | number | yes | The deal view ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "age": 1,
      "amount": "string",
      "closedDate": "string",
      "dealPipelineId": 1,
      "dealStageId": 1,
      "expectedClose": "string",
      "expectedDealValue": "string",
      "forecastCategory": 1,
      "hasProducts": true,
      "id": 1,
      "name": "Ava Chen",
      "probability": 1,
      "tags": [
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
| `age` | number |  |
| `amount` | string |  |
| `closedDate` | string |  |
| `dealPipelineId` | number |  |
| `dealStageId` | number |  |
| `expectedClose` | string |  |
| `expectedDealValue` | string |  |
| `forecastCategory` | number |  |
| `hasProducts` | boolean |  |
| `id` | number |  |
| `name` | string |  |
| `probability` | number |  |
| `tags` | array<string> |  |

## Native endpoint

Through the native Freshsales Classic API, this operation is `GET /deals/view/:viewId` (base URL `https://{{credentials.bundleAlias}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-deals.md) for the provider-specific parameters and requirements.

