# pretix: Get Organizer

Retrieves an organizer from pretix.

```
POST https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-organizer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pretix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-organizer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizer": "mindcloud-stage0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-organizer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizer": "mindcloud-stage0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizer` | string | yes | pretix organizer slug. Example: `mindcloud-stage0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "plugins": [
        "string"
      ],
      "publicUrl": "https://example.com",
      "slug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string |  |
| `plugins[]` | string |  |
| `publicUrl` | string |  |
| `slug` | string |  |

## Native endpoint

Through the native pretix API, this operation is `GET /organizers/:organizer/` (base URL `https://pretix.eu/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organizer.md) for the provider-specific parameters and requirements.

