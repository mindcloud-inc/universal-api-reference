# GoDaddy CRM: Replace All DNS Records

Replaces all DNS records for a GoDaddy domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/replace-all-dns-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoDaddy CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/replace-all-dns-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "example.com",
    "records[].type": "A",
    "records[].name": "@",
    "records[].data": "203.0.113.10"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/replace-all-dns-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "example.com",
      "records[].type": "A",
      "records[].name": "@",
      "records[].data": "203.0.113.10"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Required domain whose DNS records should be replaced Example: `example.com`. |
| `records[].type` | string | yes | Required DNS record type Default: `A`. Example: `A`. |
| `records[].name` | string | yes | Required DNS record name Default: `@`. Example: `@`. |
| `records[].data` | string | yes | Required DNS record data Example: `203.0.113.10`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GoDaddy CRM API returns.

## Native endpoint

Through the native GoDaddy CRM API, this operation is `PUT /v1/domains/:domain/records` (base URL `https://api.godaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-all-dns-records.md) for the provider-specific parameters and requirements.

