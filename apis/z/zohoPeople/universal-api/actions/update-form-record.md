# Zoho People: Update Form Record

Updates a record in a Zoho People form.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/update-form-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho People `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/update-form-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formLinkName": "https://example.com",
    "recordId": "string",
    "inputData": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/update-form-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formLinkName": "https://example.com",
      "recordId": "string",
      "inputData": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formLinkName` | string | yes | Zoho People formLinkName. Example: employee. |
| `recordId` | string | yes | Record ID of the Zoho People record to update. |
| `inputData` | string | yes | Zoho form field payload containing the fields to update. |
| `isDraft` | boolean | no | Set to true to save the updated record as a draft. |
| `tabularData` | string | no | Optional tabular section payload for rows that should be added, updated, or deleted. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Zoho People API returns.

## Native endpoint

Through the native Zoho People API, this operation is `POST /api/forms/json/:formLinkName/updateRecord` (base URL `https://people.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-form-record.md) for the provider-specific parameters and requirements.

