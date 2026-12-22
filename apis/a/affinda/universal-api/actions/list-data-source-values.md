# Affinda: List values for a data source

Retrieves values from an Affinda mapping data source.

```
POST https://connect.mindcloud.co/v2/universal/apps/affinda/actions/list-data-source-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Affinda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/affinda/actions/list-data-source-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/affinda/actions/list-data-source-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `annotation` | string | no | Filter based on annotation ID |
| `document` | string | no | Identifier of the document to apply filter lookups on if available |
| `identifier` | string | yes | Data source's identifier |
| `limit` | string | no | The numbers of results to return. |
| `offset` | string | no | The number of documents to skip before starting to collect the result set. |
| `search` | string | no | Search for specific values |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Affinda API returns.

## Native endpoint

Through the native Affinda API, this operation is `GET /v3/mapping_data_sources/:identifier/values` (base URL `https://api.us1.affinda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-data-source-values.md) for the provider-specific parameters and requirements.

