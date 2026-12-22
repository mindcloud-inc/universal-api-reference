# Pitchbox: List Custom Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-custom-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pitchbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-custom-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-custom-fields/run', {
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
      "choices": [
        "string"
      ],
      "currency": "string",
      "description": "string",
      "groupName": "Ava Chen",
      "id": 1,
      "isRequiredMilestoneChange": true,
      "isRequiredOppDetails": true,
      "isRequiredPersonalization": true,
      "label": "string",
      "name": "Ava Chen",
      "opportunityUsage": true,
      "token": "string",
      "tokenWithPrefix": "string",
      "type": "string",
      "typeIcon": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `choices` | array<string> |  |
| `currency` | string |  |
| `description` | string |  |
| `groupName` | string |  |
| `id` | number |  |
| `isRequiredMilestoneChange` | boolean |  |
| `isRequiredOppDetails` | boolean |  |
| `isRequiredPersonalization` | boolean |  |
| `label` | string |  |
| `name` | string |  |
| `opportunityUsage` | boolean |  |
| `token` | string |  |
| `tokenWithPrefix` | string |  |
| `type` | string |  |
| `typeIcon` | string |  |

## Native endpoint

Through the native Pitchbox API, this operation is `GET /api/custom_fields` (base URL `https://apiv2.pitchbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-fields.md) for the provider-specific parameters and requirements.

