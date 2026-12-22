# Calibre: Download Test Artifacts

Retrieves artifact download URLs for a page test from Calibre.

```
POST https://connect.mindcloud.co/v2/universal/apps/calibre/actions/download-test-artifacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calibre `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calibre/actions/download-test-artifacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.uuid": "string",
    "variables.artifactName": "TEST_ARTIFACT_LIGHTHOUSE",
    "variables.mediaName": "TEST_MEDIA_IMAGE"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calibre/actions/download-test-artifacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.uuid": "string",
      "variables.artifactName": "TEST_ARTIFACT_LIGHTHOUSE",
      "variables.mediaName": "TEST_MEDIA_IMAGE"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.uuid` | string | yes |  |
| `variables.artifactName` | string | yes | Default: `TEST_ARTIFACT_LIGHTHOUSE`. |
| `variables.mediaName` | string | yes | Default: `TEST_MEDIA_IMAGE`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organisation": {
        "singlePageTest": {
          "artifactURL": "https://example.com",
          "mediaURL": "https://example.com",
          "uuid": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `organisation.singlePageTest.artifactURL` | string |  |
| `organisation.singlePageTest.mediaURL` | string |  |
| `organisation.singlePageTest.uuid` | string |  |

## Native endpoint

Through the native Calibre API, this operation is `POST /graphql` (base URL `https://api.calibreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-test-artifacts.md) for the provider-specific parameters and requirements.

