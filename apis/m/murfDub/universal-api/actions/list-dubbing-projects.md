# Murf Dub: List Dubbing Projects

Retrieves dubbing projects from Murf Dub.

```
POST https://connect.mindcloud.co/v2/universal/apps/murfDub/actions/list-dubbing-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Murf Dub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/murfDub/actions/list-dubbing-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/murfDub/actions/list-dubbing-projects/run', {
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
| `limit` | number | no | Number of projects to return. |
| `next` | string | no | Next page iterator returned by the previous response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "next": "string",
      "projects": [
        {
          "description": "string",
          "dubbing_type": "string",
          "name": "Ava Chen",
          "project_id": "string",
          "source_locale": "string",
          "target_locales": [
            "string"
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `next` | string |  |
| `projects[].description` | string |  |
| `projects[].dubbing_type` | string |  |
| `projects[].name` | string |  |
| `projects[].project_id` | string |  |
| `projects[].source_locale` | string |  |
| `projects[].target_locales` | array<string> |  |

## Native endpoint

Through the native Murf Dub API, this operation is `GET /v1/murfdub/projects/list` (base URL `https://api.murf.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dubbing-projects.md) for the provider-specific parameters and requirements.

