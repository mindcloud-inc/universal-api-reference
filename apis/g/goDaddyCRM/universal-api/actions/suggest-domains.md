# GoDaddy CRM: Suggest Domains

Suggests domains with the GoDaddy API.

```
POST https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/suggest-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoDaddy CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/suggest-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/suggest-domains/run', {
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
| `query` | string | no | Domain name or keywords for which alternative domains will be suggested. |
| `limit` | number | no | Maximum number of suggestions to return. Default: `10`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | no | Two-letter ISO country code used as a target region hint. |
| `city` | string | no | City name used as a target region hint. |
| `sources[]` | array<string> | no | Suggestion sources to query. |
| `tlds[]` | array<string> | no | Top-level domains to include in suggestions. |
| `lengthMax` | number | no | Maximum length of the second-level domain. |
| `lengthMin` | number | no | Minimum length of the second-level domain. |
| `waitMs` | number | no | Maximum amount of time, in milliseconds, to wait for responses. Default: `1000`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GoDaddy CRM API returns.

## Native endpoint

Through the native GoDaddy CRM API, this operation is `GET /v1/domains/suggest` (base URL `https://api.godaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/suggest-domains.md) for the provider-specific parameters and requirements.

