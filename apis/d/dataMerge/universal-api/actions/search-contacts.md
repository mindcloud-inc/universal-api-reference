# DataMerge: Search Contacts

Starts a DataMerge contact search by company and filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataMerge/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataMerge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataMerge/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "maxResultsPerCompany": 1,
    "enrichFields[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataMerge/actions/search-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "maxResultsPerCompany": 1,
      "enrichFields[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domains[]` | array<string> | no |  |
| `companyList` | string | no |  |
| `maxResultsPerCompany` | number | yes |  |
| `location` | object | no |  |
| `jobTitles` | object | no |  |
| `personaId` | string | no |  |
| `list` | string | no |  |
| `enrichFields[]` | array<string> | yes |  |
| `webhook` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native DataMerge API returns.

## Native endpoint

Through the native DataMerge API, this operation is `POST /v1/contact/search` (base URL `https://api.datamerge.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

