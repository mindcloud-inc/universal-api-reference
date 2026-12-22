# Runn: Get Rate Card



```
POST https://connect.mindcloud.co/v2/universal/apps/runn/actions/get-rate-card/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Runn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runn/actions/get-rate-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "rateCardId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runn/actions/get-rate-card/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "rateCardId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rateCardId` | number | yes | Runn rate card ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "isArchived": true,
      "name": "Ava Chen",
      "rateType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Rate card ID. |
| `isArchived` | boolean | Whether the rate card is archived. |
| `name` | string | Rate card name. |
| `rateType` | string | Rate type. |

## Native endpoint

Through the native Runn API, this operation is `GET /rate-cards/{{rateCardId}}` (base URL `https://api.runn.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rate-card.md) for the provider-specific parameters and requirements.

