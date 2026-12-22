# Calibre: Download Snapshot Artifacts

Retrieves artifact download URLs for a snapshot from Calibre.

```
POST https://connect.mindcloud.co/v2/universal/apps/calibre/actions/download-snapshot-artifacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calibre `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calibre/actions/download-snapshot-artifacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.site": "string",
    "variables.snapshotIid": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calibre/actions/download-snapshot-artifacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.site": "string",
      "variables.snapshotIid": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.site` | string | yes | Site slug, found in site settings. |
| `variables.snapshotIid` | number | yes | Snapshot IID used by the documented snapshot APIs. |
| `variables.artifactName` | string | no | Snapshot test artifact enum value. Default: `TEST_ARTIFACT_LIGHTHOUSE`. |
| `variables.mediaName` | string | no | Snapshot media enum value. Default: `TEST_MEDIA_IMAGE`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organisation": {
        "site": {
          "snapshotsList": {
            "nodes": [
              {
                "htmlUrl": "https://example.com",
                "id": "string",
                "iid": 1,
                "status": "string",
                "tests": [
                  {
                    "artifactURL": "https://example.com",
                    "mediaURL": "https://example.com",
                    "status": "string",
                    "uuid": "string"
                  }
                ],
                "uuid": "string"
              }
            ]
          }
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
| `organisation.site.snapshotsList.nodes[].htmlUrl` | string |  |
| `organisation.site.snapshotsList.nodes[].id` | string |  |
| `organisation.site.snapshotsList.nodes[].iid` | number |  |
| `organisation.site.snapshotsList.nodes[].status` | string |  |
| `organisation.site.snapshotsList.nodes[].tests[].artifactURL` | string |  |
| `organisation.site.snapshotsList.nodes[].tests[].mediaURL` | string |  |
| `organisation.site.snapshotsList.nodes[].tests[].status` | string |  |
| `organisation.site.snapshotsList.nodes[].tests[].uuid` | string |  |
| `organisation.site.snapshotsList.nodes[].uuid` | string |  |

## Native endpoint

Through the native Calibre API, this operation is `POST /graphql` (base URL `https://api.calibreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-snapshot-artifacts.md) for the provider-specific parameters and requirements.

