# Voiceflow: Fetch Project

Retrieves exported project files from Voiceflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/fetch-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voiceflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/fetch-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "versionId": "development"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/fetch-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "versionId": "development"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `versionId` | string | yes | Voiceflow project version ID, or the alias development or production when used with the projectID header. Example: `development`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `prototype` | string | no | Return the concise .vfr export when true. Example: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_version": "string",
      "diagrams": {},
      "flows": [
        {}
      ],
      "project": {
        "_id": "string",
        "devVersion": "string",
        "liveVersion": "string",
        "name": "Ava Chen",
        "platform": "string"
      },
      "transcriptEvaluations": [
        {}
      ],
      "variables": [
        {}
      ],
      "version": {
        "_id": "string",
        "name": "Ava Chen",
        "projectID": "string",
        "rootDiagramID": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_version` | string | Export format version. |
| `diagrams` | object | Project diagram definitions keyed by diagram ID. |
| `flows` | array<object> | Flow definitions included in the export. |
| `project._id` | string | Project ID. |
| `project.devVersion` | string | Development version ID. |
| `project.liveVersion` | string | Published version ID. |
| `project.name` | string | Project name. |
| `project.platform` | string | Primary project platform. |
| `transcriptEvaluations` | array<object> | Transcript evaluations included in the export. |
| `variables` | array<object> | Version variables included in the export. |
| `version._id` | string | Fetched version ID. |
| `version.name` | string | Fetched version name. |
| `version.projectID` | string | Owning project ID for the version. |
| `version.rootDiagramID` | string | Root diagram ID for the version. |

## Native endpoint

Through the native Voiceflow API, this operation is `GET https://api.voiceflow.com/v2/versions/:versionId/export` (base URL `https://general-runtime.voiceflow.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-project.md) for the provider-specific parameters and requirements.

