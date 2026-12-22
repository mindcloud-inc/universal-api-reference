# ReleaseNotes: Get Latest Release

Retrieves the latest release from ReleaseNotes.

```
POST https://connect.mindcloud.co/v2/universal/apps/releaseNotes/actions/get-latest-release/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ReleaseNotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/releaseNotes/actions/get-latest-release/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "11233"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/releaseNotes/actions/get-latest-release/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "11233"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The numeric Project ID shown in ReleaseNotes URLs like /manage/project/1234/releases/4321. Example: `11233`. |
| `tags` | string | no | Optional comma-separated tag names to filter the latest matching release, for example article,editor. Example: `article,editor`. |
| `releasedSince` | string | no | Optional YYYY-MM-DD date to return only the latest release published on or after that date. Example: `2022-10-01`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "externalId": "string",
      "featuredImage": "string",
      "featuredImageUrl": "https://example.com",
      "id": "string",
      "involved": [
        {
          "avatar": "string",
          "name": "Ava Chen"
        }
      ],
      "owner": {
        "avatar": "string",
        "name": "Ava Chen"
      },
      "private": true,
      "releasedAt": 1,
      "releasedAtHuman": "string",
      "socialImage": "string",
      "status": "string",
      "title": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `externalId` | string |  |
| `featuredImage` | string |  |
| `featuredImageUrl` | string |  |
| `id` | string |  |
| `involved[].avatar` | string |  |
| `involved[].name` | string |  |
| `owner.avatar` | string |  |
| `owner.name` | string |  |
| `private` | boolean |  |
| `releasedAt` | number |  |
| `releasedAtHuman` | string |  |
| `socialImage` | string |  |
| `status` | string |  |
| `title` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native ReleaseNotes API, this operation is `GET /projects/:projectId/releases/latest` (base URL `https://api.releasenotes.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-latest-release.md) for the provider-specific parameters and requirements.

