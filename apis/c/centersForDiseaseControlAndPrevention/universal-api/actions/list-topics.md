# Centers for Disease Control and Prevention: List Topics

Retrieves topics from CDC Content Services.

```
POST https://connect.mindcloud.co/v2/universal/apps/centersForDiseaseControlAndPrevention/actions/list-topics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Centers for Disease Control and Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centersForDiseaseControlAndPrevention/actions/list-topics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centersForDiseaseControlAndPrevention/actions/list-topics/run', {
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
| `language` | string | no | Comma-separated language names. Defaults to English. |
| `mediaType` | string | no | Filter topics using media type. |
| `showChild` | boolean | no | Return sub-topics in the items attribute when true. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "displayOrdinal": 1,
      "id": 1,
      "items": [
        {}
      ],
      "language": "string",
      "mediaUsageCount": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `displayOrdinal` | number |  |
| `id` | number |  |
| `items` | array<object> |  |
| `language` | string |  |
| `mediaUsageCount` | number |  |
| `name` | string |  |

## Native endpoint

Through the native Centers for Disease Control and Prevention API, this operation is `GET /v2/resources/topics` (base URL `https://tools.cdc.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-topics.md) for the provider-specific parameters and requirements.

