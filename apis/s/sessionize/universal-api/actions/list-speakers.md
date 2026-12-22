# Sessionize: List Speakers

Retrieves event speaker profiles from Sessionize.

```
POST https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/list-speakers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sessionize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/list-speakers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endpointId": "jl4ktls0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/list-speakers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endpointId": "jl4ktls0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endpointId` | string | yes | Sessionize event API endpoint ID from URLs like https://sessionize.com/api/v2/{endpointId}/view/Speakers. Default: `jl4ktls0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bio": "string",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": "string",
      "isTopSpeaker": true,
      "lastName": "Chen",
      "links": [
        {}
      ],
      "profilePicture": "https://example.com",
      "sessions": [
        {}
      ],
      "tagLine": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bio` | string | Speaker biography. |
| `firstName` | string | Speaker first name. |
| `fullName` | string | Speaker full name. |
| `id` | string | Speaker identifier. |
| `isTopSpeaker` | boolean | Whether the speaker is marked as top speaker. |
| `lastName` | string | Speaker last name. |
| `links` | array<object> | Speaker profile links. |
| `profilePicture` | string | Speaker profile image URL. |
| `sessions` | array<object> | Sessions for the speaker. |
| `tagLine` | string | Speaker tagline. |

## Native endpoint

Through the native Sessionize API, this operation is `GET /api/v2/:endpointId/view/Speakers` (base URL `https://sessionize.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-speakers.md) for the provider-specific parameters and requirements.

