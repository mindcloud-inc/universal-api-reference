# Swarm: Get Post Reactions

Retrieves reactions for a post from Swarm.

```
POST https://connect.mindcloud.co/v2/universal/apps/swarm/actions/get-post-reactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swarm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swarm/actions/get-post-reactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swarm/actions/get-post-reactions/run', {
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
| `postUrn` | string | no | LinkedIn post URN used in the route path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pages": 1,
      "results": [
        {}
      ],
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pages` | number |  |
| `results` | array<object> |  |
| `totalResults` | number |  |

## Native endpoint

Through the native Swarm API, this operation is `GET /social/post/:postUrn/reactions` (base URL `https://bee.theswarm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-post-reactions.md) for the provider-specific parameters and requirements.

