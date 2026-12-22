# PyPI: Get Project Files Index

Retrieves distribution download URLs for a PyPI project.

```
POST https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-project-files-index/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PyPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-project-files-index/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "sampleproject"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-project-files-index/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "sampleproject"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | The normalized PyPI project name whose file index you want to list. Example: `sampleproject`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alternate-locations": [
        "string"
      ],
      "files": [
        {}
      ],
      "meta": {},
      "name": "Ava Chen",
      "project-status": {},
      "versions": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alternate-locations` | array<string> | Alternate locations for the project index when present. |
| `files` | array<object> | Distribution files published for the project. |
| `meta` | object | Index metadata including API version and serial. |
| `name` | string | Normalized project name. |
| `project-status` | object | Project status flags returned by the simple API. |
| `versions` | array<string> | Versions known to the simple API. |

## Native endpoint

Through the native PyPI API, this operation is `GET /simple/:project/` (base URL `https://pypi.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-files-index.md) for the provider-specific parameters and requirements.

