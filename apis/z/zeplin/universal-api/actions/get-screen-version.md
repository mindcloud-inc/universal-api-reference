# Zeplin: Get Screen Version

Retrieves a screen version from Zeplin.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/get-screen-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zeplin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/get-screen-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "screenId": "string",
    "versionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/get-screen-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "screenId": "string",
      "versionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Project id |
| `screenId` | string | yes | Screen id |
| `versionId` | string | yes | Screen version id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assets": [
        {}
      ],
      "background_color": {},
      "commit": {},
      "creator": {},
      "density_scale": 1,
      "height": 1,
      "id": "string",
      "image_url": "https://example.com",
      "layers": [
        {}
      ],
      "links": [
        {}
      ],
      "source": "string",
      "source_file_url": "https://example.com",
      "thumbnails": {},
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assets` | array<object> |  |
| `background_color` | object |  |
| `commit` | object |  |
| `creator` | object |  |
| `density_scale` | number |  |
| `height` | number |  |
| `id` | string |  |
| `image_url` | string |  |
| `layers` | array<object> |  |
| `links` | array<object> |  |
| `source` | string |  |
| `source_file_url` | string |  |
| `thumbnails` | object |  |
| `width` | number |  |

## Native endpoint

Through the native Zeplin API, this operation is `GET /projects/{project_id}/screens/{screen_id}/versions/{version_id}` (base URL `https://api.zeplin.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-screen-version.md) for the provider-specific parameters and requirements.

