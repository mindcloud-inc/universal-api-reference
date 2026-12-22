# LaunchNotes: Get Announcement



```
POST https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/get-announcement/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaunchNotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/get-announcement/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/get-announcement/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Announcement identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "authorWithFallback": "string",
      "headline": "string",
      "id": "string",
      "publicPermalink": "https://example.com",
      "publishedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the announcement is archived. |
| `authorWithFallback` | string | Announcement author fallback label. |
| `headline` | string | Announcement headline. |
| `id` | string | Announcement identifier. |
| `publicPermalink` | string | Public permalink. |
| `publishedAt` | date | Announcement publish timestamp. |

## Native endpoint

Through the native LaunchNotes API, this operation is `POST /graphql` (base URL `https://app.launchnotes.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-announcement.md) for the provider-specific parameters and requirements.

