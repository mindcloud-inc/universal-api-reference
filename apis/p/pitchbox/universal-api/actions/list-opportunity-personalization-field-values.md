# Pitchbox: List Opportunity Personalization Field Values



```
POST https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-opportunity-personalization-field-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pitchbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-opportunity-personalization-field-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "opportunityId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-opportunity-personalization-field-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "opportunityId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `opportunityId` | number | yes | The opportunity id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "personalizationField": {
        "id": 1,
        "token": "string"
      },
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `personalizationField.id` | number |  |
| `personalizationField.token` | string |  |
| `value` | string |  |

## Native endpoint

Through the native Pitchbox API, this operation is `GET /api/opportunities/:opportunityId/personalization` (base URL `https://apiv2.pitchbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-opportunity-personalization-field-values.md) for the provider-specific parameters and requirements.

