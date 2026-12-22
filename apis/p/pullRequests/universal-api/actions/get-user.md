# 24 Pull Requests: Get User

Retrieves a user from 24 Pull Requests.

```
POST https://connect.mindcloud.co/v2/universal/apps/pullRequests/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 24 Pull Requests `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pullRequests/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nickname": "andrew"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pullRequests/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nickname": "andrew"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nickname` | string | yes | 24 Pull Requests user nickname from the user URL. Example: `andrew`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contributions_count": 1,
      "github_profile": "https://example.com",
      "gravatar_id": "string",
      "id": 1,
      "link": "https://example.com",
      "nickname": "Ava Chen",
      "organisations": [
        {}
      ],
      "pull_requests": [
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
| `contributions_count` | number | Contribution count. |
| `github_profile` | string | GitHub profile URL. |
| `gravatar_id` | string | Gravatar identifier. |
| `id` | number | 24 Pull Requests user ID. |
| `link` | string | 24 Pull Requests user page. |
| `nickname` | string | User nickname. |
| `organisations` | array<object> | Organisations for the user. |
| `pull_requests` | array<object> | User contributions. |

## Native endpoint

Through the native 24 Pull Requests API, this operation is `GET /users/:nickname.json` (base URL `https://24pullrequests.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

