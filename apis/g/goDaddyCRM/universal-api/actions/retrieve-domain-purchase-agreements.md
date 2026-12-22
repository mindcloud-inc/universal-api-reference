# GoDaddy CRM: Retrieve Domain Purchase Agreements

Retrieves domain purchase agreements from GoDaddy.

```
POST https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/retrieve-domain-purchase-agreements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoDaddy CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/retrieve-domain-purchase-agreements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tlds[]": [
      "string"
    ],
    "privacy": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/retrieve-domain-purchase-agreements/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tlds[]": ["string"],
      "privacy": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tlds[]` | array<string> | yes | List of TLDs whose legal agreements should be retrieved. |
| `privacy` | boolean | yes | Whether privacy has been requested. |
| `forTransfer` | boolean | no | Whether a domain transfer has been requested. Default: `false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GoDaddy CRM API returns.

## Native endpoint

Through the native GoDaddy CRM API, this operation is `GET /v1/domains/agreements` (base URL `https://api.godaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-domain-purchase-agreements.md) for the provider-specific parameters and requirements.

