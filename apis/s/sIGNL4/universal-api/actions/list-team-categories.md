# SIGNL4: List Team Categories

Retrieves categories for a team from SIGNL4.

```
POST https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-team-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SIGNL4 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-team-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-team-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | ID of the team the categories belong to |

## Response

```json
{
  "success": true,
  "data": [
    {
      "augmentations": [
        {}
      ],
      "color": "string",
      "enrichments": {
        "id": "string",
        "name": "Ava Chen",
        "type": 1,
        "value": "string"
      },
      "id": "string",
      "imageName": "Ava Chen",
      "isDefault": true,
      "keywordMatching": 1,
      "keywords": [
        "string"
      ],
      "keywordsExcluded": [
        "string"
      ],
      "name": "Ava Chen",
      "options": 1,
      "order": 1,
      "teamId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `augmentations` | array<object> |  |
| `color` | string |  |
| `enrichments` | array<object> |  |
| `enrichments.id` | string |  |
| `enrichments.name` | string |  |
| `enrichments.type` | number |  |
| `enrichments.value` | string |  |
| `id` | string |  |
| `imageName` | string |  |
| `isDefault` | boolean |  |
| `keywordMatching` | number |  |
| `keywords` | array<string> |  |
| `keywordsExcluded` | array<string> |  |
| `name` | string |  |
| `options` | number |  |
| `order` | number |  |
| `teamId` | string |  |

## Native endpoint

Through the native SIGNL4 API, this operation is `GET /v2/categories/{teamId}` (base URL `https://connect.signl4.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-team-categories.md) for the provider-specific parameters and requirements.

