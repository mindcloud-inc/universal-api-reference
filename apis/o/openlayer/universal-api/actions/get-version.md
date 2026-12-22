# Openlayer: Get Version

Retrieves version details from the Openlayer API.

```
POST https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Openlayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "versionId": "67ef0916-c639-4a06-9309-62e906234bb7"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "versionId": "67ef0916-c639-4a06-9309-62e906234bb7"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `versionId` | string | yes | The project version ID. Default: `67ef0916-c639-4a06-9309-62e906234bb7`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commit": {
        "id": "string",
        "message": "string",
        "source": "string"
      },
      "dateCreated": "string",
      "deploymentStatus": "string",
      "failingGoalCount": 1,
      "id": "string",
      "links": {
        "app": "https://example.com"
      },
      "passingGoalCount": 1,
      "projectId": "string",
      "status": "string",
      "totalGoalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commit.id` | string |  |
| `commit.message` | string |  |
| `commit.source` | string |  |
| `dateCreated` | string |  |
| `deploymentStatus` | string |  |
| `failingGoalCount` | number |  |
| `id` | string |  |
| `links.app` | string |  |
| `passingGoalCount` | number |  |
| `projectId` | string |  |
| `status` | string |  |
| `totalGoalCount` | number |  |

## Native endpoint

Through the native Openlayer API, this operation is `GET /versions/:versionId` (base URL `https://api.openlayer.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-version.md) for the provider-specific parameters and requirements.

