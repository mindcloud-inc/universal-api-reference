# WorkAdventure: Get world details

Retrieves details for a WorkAdventure world by slug.

```
POST https://connect.mindcloud.co/v2/universal/apps/workAdventure/actions/get-world-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WorkAdventure `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workAdventure/actions/get-world-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "worldSlug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workAdventure/actions/get-world-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "worldSlug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `worldSlug` | string | yes | The world slug from the WorkAdventure world URL, for example `mindcloud`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activated": true,
      "created_at": "string",
      "is_premium": true,
      "max_user_capacity": 1,
      "name": "Ava Chen",
      "slug": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activated` | boolean |  |
| `created_at` | string |  |
| `is_premium` | boolean |  |
| `max_user_capacity` | number |  |
| `name` | string |  |
| `slug` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native WorkAdventure API, this operation is `GET /api/v1/worlds/:worldSlug` (base URL `https://admin.workadventu.re`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-world-details.md) for the provider-specific parameters and requirements.

