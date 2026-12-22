# Bluesky: Get Profile

Retrieves a Bluesky profile by handle or DID.

```
POST https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bluesky `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "actor": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "actor": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `actor` | string | yes | Handle or DID of the profile to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "associated": {},
      "avatar": "string",
      "banner": "string",
      "createdAt": "string",
      "description": "string",
      "did": "string",
      "displayName": "Ava Chen",
      "followersCount": 1,
      "followsCount": 1,
      "handle": "string",
      "indexedAt": "string",
      "labels": [
        {}
      ],
      "pinnedPost": {},
      "postsCount": 1,
      "verification": {},
      "viewer": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `associated` | object |  |
| `avatar` | string |  |
| `banner` | string |  |
| `createdAt` | string |  |
| `description` | string |  |
| `did` | string |  |
| `displayName` | string |  |
| `followersCount` | number |  |
| `followsCount` | number |  |
| `handle` | string |  |
| `indexedAt` | string |  |
| `labels` | array<object> |  |
| `pinnedPost` | object |  |
| `postsCount` | number |  |
| `verification` | object |  |
| `viewer` | object |  |

## Native endpoint

Through the native Bluesky API, this operation is `GET /xrpc/app.bsky.actor.getProfile` (base URL `{{credentials.pdsUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profile.md) for the provider-specific parameters and requirements.

