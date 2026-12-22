# PyPI: Get Release Metadata

Retrieves release metadata, ownership, and vulnerabilities from PyPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-release-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PyPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-release-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "sampleproject",
    "version": "4.0.0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-release-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "sampleproject",
      "version": "4.0.0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | The normalized PyPI project name to inspect. Example: `sampleproject`. |
| `version` | string | yes | The release version string to inspect. Example: `4.0.0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "info": {},
      "last_serial": 1,
      "ownership": {},
      "urls": [
        {}
      ],
      "vulnerabilities": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `info` | object | Release metadata for the requested version. |
| `last_serial` | number | Latest serial for the release. |
| `ownership` | object | Project ownership and organization details. |
| `urls` | array<object> | Distribution files for the requested release. |
| `vulnerabilities` | array<object> | Known vulnerabilities for the requested release. |

## Native endpoint

Through the native PyPI API, this operation is `GET /pypi/:project/:version/json` (base URL `https://pypi.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-release-metadata.md) for the provider-specific parameters and requirements.

