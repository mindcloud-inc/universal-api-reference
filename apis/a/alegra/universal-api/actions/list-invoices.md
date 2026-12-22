# Alegra: List Invoices

Retrieves sales invoices from your Alegra account.

```
POST https://connect.mindcloud.co/v2/universal/apps/alegra/actions/list-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alegra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alegra/actions/list-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alegra/actions/list-invoices/run', {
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
| `start` | number | no |  |
| `limit` | number | no |  |
| `orderDirection` | string | no |  |
| `orderField` | string | no |  |
| `metadata` | boolean | no |  |
| `id` | string | no |  |
| `date` | string | no |  |
| `dueDate` | string | no |  |
| `status` | string | no |  |
| `clientId` | string | no |  |
| `clientName` | string | no |  |
| `clientIdentification` | string | no |  |
| `numbertemplateFullNumber` | string | no |  |
| `itemId` | string | no |  |
| `dateAfter` | string | no |  |
| `dateAfterOrNow` | string | no |  |
| `dateBefore` | string | no |  |
| `dateBeforeOrNow` | string | no |  |
| `duedateAfter` | string | no |  |
| `duedateAfterOrNow` | string | no |  |
| `duedateBefore` | string | no |  |
| `duedateBeforeOrNow` | string | no |  |
| `toReplace` | boolean | no |  |
| `download` | boolean | no |  |
| `downloadType` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Alegra API returns.

## Native endpoint

Through the native Alegra API, this operation is `GET /invoices` (base URL `https://api.alegra.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-invoices.md) for the provider-specific parameters and requirements.

