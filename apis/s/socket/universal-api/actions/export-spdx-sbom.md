# Socket: Export SPDX SBOM

Exports a Socket SBOM in SPDX format.

```
POST https://connect.mindcloud.co/v2/universal/apps/socket/actions/export-spdx-sbom/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/export-spdx-sbom/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socket/actions/export-spdx-sbom/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationInfo": {
        "created": "string",
        "creators": [
          "string"
        ]
      },
      "dataLicense": "string",
      "documentDescribes": [
        "string"
      ],
      "documentNamespace": "Ava Chen",
      "name": "Ava Chen",
      "packages": [
        {
          "checksums": [
            {}
          ],
          "description": "string",
          "downloadLocation": "string",
          "externalRefs": [
            {}
          ],
          "filesAnalyzed": true,
          "homepage": "string",
          "licenseDeclared": "string",
          "name": "Ava Chen",
          "packageFileName": "Ava Chen",
          "primaryPackagePurpose": "string",
          "sPDXID": "string",
          "versionInfo": "string"
        }
      ],
      "relationships": [
        {
          "relatedSpdxElement": "string",
          "relationshipType": "string",
          "spdxElementId": "string"
        }
      ],
      "sPDXID": "string",
      "spdxVersion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationInfo` | object |  |
| `creationInfo.created` | string |  |
| `creationInfo.creators` | array<string> |  |
| `dataLicense` | string |  |
| `documentDescribes` | array<string> |  |
| `documentNamespace` | string |  |
| `name` | string |  |
| `packages` | array<object> |  |
| `packages[]` | object |  |
| `packages[].checksums` | array<object> |  |
| `packages[].checksums[]` | object |  |
| `packages[].description` | string |  |
| `packages[].downloadLocation` | string |  |
| `packages[].externalRefs` | array<object> |  |
| `packages[].externalRefs[]` | object |  |
| `packages[].filesAnalyzed` | boolean |  |
| `packages[].homepage` | string |  |
| `packages[].licenseDeclared` | string |  |
| `packages[].name` | string |  |
| `packages[].packageFileName` | string |  |
| `packages[].primaryPackagePurpose` | string |  |
| `packages[].sPDXID` | string |  |
| `packages[].versionInfo` | string |  |
| `relationships` | array<object> |  |
| `relationships[]` | object |  |
| `relationships[].relatedSpdxElement` | string |  |
| `relationships[].relationshipType` | string |  |
| `relationships[].spdxElementId` | string |  |
| `sPDXID` | string |  |
| `spdxVersion` | string |  |

## Native endpoint

Through the native Socket API, this operation is `GET /orgs/:org_slug/export/spdx/:id` (base URL `https://api.socket.dev/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-spdx-sbom.md) for the provider-specific parameters and requirements.

