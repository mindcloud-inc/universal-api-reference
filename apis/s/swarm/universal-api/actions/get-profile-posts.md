# Swarm: Get Profile Posts

Retrieves profile posts from Swarm by LinkedIn ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/swarm/actions/get-profile-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swarm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swarm/actions/get-profile-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swarm/actions/get-profile-posts/run', {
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
| `linkedinID` | string | no | LinkedIn profile slug to retrieve posts for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "paginationToken": "string",
      "posts": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `paginationToken` | string |  |
| `posts` | array<object> |  |

## Native endpoint

Through the native Swarm API, this operation is `GET /social/profile/posts` (base URL `https://bee.theswarm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profile-posts.md) for the provider-specific parameters and requirements.

