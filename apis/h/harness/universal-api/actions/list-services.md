# Harness: List Services

Retrieves services from Harness.

```
POST https://connect.mindcloud.co/v2/universal/apps/harness/actions/list-services/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harness `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harness/actions/list-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harness/actions/list-services/run', {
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
| `deploymentTemplateIdentifier` | string | no | Deployment template identifier filter. |
| `gitOpsEnabled` | boolean | no | Filter by GitOps enabled services. |
| `includeAllServicesAccessibleAtScope` | boolean | no | Include all accessible services at the current scope. Default: `false`. |
| `searchTerm` | string | no | Search term to include in the list response. |
| `serviceIdentifiers` | list<string> | no | Service identifiers to include. |
| `sort` | string | no | Sorting criteria for the services list. |
| `type` | string | no | Service type filter. |
| `versionLabel` | string | no | Version label filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "empty": true,
      "pageIndex": 1,
      "pageItemCount": 1,
      "pageSize": 1,
      "totalItems": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `empty` | boolean | Whether the page has no services. |
| `pageIndex` | number | Zero-based page index. |
| `pageItemCount` | number | Services returned in this page. |
| `pageSize` | number | Requested page size. |
| `totalItems` | number | Total number of services. |
| `totalPages` | number | Total number of pages. |

## Native endpoint

Through the native Harness API, this operation is `GET /ng/api/servicesV2` (base URL `https://app.harness.io/gateway`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-services.md) for the provider-specific parameters and requirements.

