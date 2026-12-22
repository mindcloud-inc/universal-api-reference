# GoDaddy CRM: Delete DNS Records By Type And Name

Deletes DNS records from a GoDaddy domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/delete-dns-records-by-type-and-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoDaddy CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/delete-dns-records-by-type-and-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "example.com",
    "type": "A",
    "name": "@"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/delete-dns-records-by-type-and-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "example.com",
      "type": "A",
      "name": "@"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Required domain whose DNS records should be deleted Example: `example.com`. |
| `type` | string | yes | Required DNS record type to delete Default: `A`. Example: `A`. |
| `name` | string | yes | Required DNS record name to delete Default: `@`. Example: `@`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GoDaddy CRM API returns.

## Native endpoint

Through the native GoDaddy CRM API, this operation is `DELETE /v1/domains/:domain/records/:type/:name` (base URL `https://api.godaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-dns-records-by-type-and-name.md) for the provider-specific parameters and requirements.

