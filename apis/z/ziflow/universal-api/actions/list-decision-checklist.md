# Ziflow: List Decision Checklist

Retrieves decision checklist settings from Ziflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-decision-checklist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ziflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-decision-checklist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-decision-checklist/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "display_text": "string",
      "mandatory": true,
      "multiple_selection": true,
      "options": [
        {
          "id": "string",
          "label": "string",
          "order": 1,
          "text_field_available": true
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `display_text` | string |  |
| `mandatory` | boolean |  |
| `multiple_selection` | boolean |  |
| `options[].id` | string |  |
| `options[].label` | string |  |
| `options[].order` | number |  |
| `options[].text_field_available` | boolean |  |

## Native endpoint

Through the native Ziflow API, this operation is `GET /decision-checklist` (base URL `https://api.ziflow.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-decision-checklist.md) for the provider-specific parameters and requirements.

