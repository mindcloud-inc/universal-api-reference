# Bigin by Zoho CRM: Upsert Records

Creates or updates records in a Bigin by Zoho CRM module.

```
POST https://connect.mindcloud.co/v2/universal/apps/biginByZohoCRM/actions/upsert-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bigin by Zoho CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/biginByZohoCRM/actions/upsert-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moduleApiName": "Ava Chen",
    "data[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/biginByZohoCRM/actions/upsert-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "moduleApiName": "Ava Chen",
      "data[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `moduleApiName` | string | yes | The Bigin module API name, such as Contacts, Accounts, or Pipelines. |
| `data[]` | array<object> | yes | Array of record objects to insert or update. Use Bigin field API names inside each object. |
| `duplicateCheckFields[]` | array<string> | no | Optional field API names to use for duplicate detection. |
| `trigger[]` | array<string> | no | Optional workflow trigger controls. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bigin by Zoho CRM API returns.

## Native endpoint

Through the native Bigin by Zoho CRM API, this operation is `POST /:module_api_name/upsert` (base URL `{{credentials.accessTokenRequest.api_domain}}/bigin/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-records.md) for the provider-specific parameters and requirements.

