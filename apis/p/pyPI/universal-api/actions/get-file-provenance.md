# PyPI: Get File Provenance

Retrieves provenance for a PyPI distribution file.

```
POST https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-file-provenance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PyPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-file-provenance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "sampleproject",
    "version": "4.0.0",
    "filename": "sampleproject-4.0.0.tar.gz"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-file-provenance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "sampleproject",
      "version": "4.0.0",
      "filename": "sampleproject-4.0.0.tar.gz"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | The normalized PyPI project name. Example: `sampleproject`. |
| `version` | string | yes | The release version that owns the uploaded file. Example: `4.0.0`. |
| `filename` | string | yes | The exact distribution filename, including extension. Example: `sampleproject-4.0.0.tar.gz`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attestation_bundles": [
        {}
      ],
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attestation_bundles` | array<object> | Provenance bundles for the requested distribution file. |
| `version` | string | Integrity API version. |

## Native endpoint

Through the native PyPI API, this operation is `GET /integrity/:project/:version/:filename/provenance` (base URL `https://pypi.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-provenance.md) for the provider-specific parameters and requirements.

