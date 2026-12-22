# Salesforce: Query (SOQL)

Use raw SOQL syntax to Query your Salesforce Org.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesForce/actions/query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesforce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesForce/actions/query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesForce/actions/query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `apiVersion` | string | no | Salesforce REST API version for this query, including the v prefix (for example, v66.0). Defaults to v61.0 to preserve existing Query behavior. DebitMemo requires v65.0 or later and the appropriate Revenue Cloud Billing license and permissions. Default: `v61.0`. Example: `v66.0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "type": "string",
        "url": "https://example.com"
      },
      "createdDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "lastModifiedDate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.type` | string |  |
| `attributes.url` | string |  |
| `createdDate` | date |  |
| `id` | string |  |
| `lastModifiedDate` | date |  |
| `name` | string |  |

## Native endpoint

Through the native Salesforce API, this operation is `GET services/data/:apiVersion/query` (base URL `https://{{credentials.companyDomainName}}.my.salesforce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query.md) for the provider-specific parameters and requirements.

