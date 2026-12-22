# OpenSanctions: Get Reconciliation Manifest



```
POST https://connect.mindcloud.co/v2/universal/apps/openSanctions/actions/get-reconciliation-manifest/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenSanctions `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSanctions/actions/get-reconciliation-manifest/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset": "default"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openSanctions/actions/get-reconciliation-manifest/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataset": "default"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataset` | string | yes | Data source or collection name to scope the reconciliation manifest to. Default: `default`. Example: `default`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchSize": 1,
      "defaultTypes": [
        {}
      ],
      "documentation": "string",
      "extend": {},
      "identifierSpace": "string",
      "name": "Ava Chen",
      "preview": {},
      "schemaSpace": "string",
      "suggest": {},
      "versions": [
        "string"
      ],
      "view": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchSize` | number | Suggested batch size. |
| `defaultTypes` | array<object> | Default reconciliation entity types. |
| `documentation` | string | Provider documentation URL. |
| `extend` | object | Extension endpoint descriptors. |
| `identifierSpace` | string | Identifier namespace URL. |
| `name` | string | Manifest display name. |
| `preview` | object | Preview link template and dimensions. |
| `schemaSpace` | string | Schema namespace URL. |
| `suggest` | object | Suggestion endpoint descriptors. |
| `versions` | array<string> | Supported reconciliation API versions. |
| `view` | object | Entity view link template. |

## Native endpoint

Through the native OpenSanctions API, this operation is `GET /reconcile/:dataset` (base URL `https://api.opensanctions.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-reconciliation-manifest.md) for the provider-specific parameters and requirements.

