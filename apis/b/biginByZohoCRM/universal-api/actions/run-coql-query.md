# Bigin by Zoho CRM: Run COQL Query

Runs a COQL query in Bigin by Zoho CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/biginByZohoCRM/actions/run-coql-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bigin by Zoho CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/biginByZohoCRM/actions/run-coql-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "selectQuery": "select id, Last_Name from Contacts where Last_Name is not null limit 10"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/biginByZohoCRM/actions/run-coql-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "selectQuery": "select id, Last_Name from Contacts where Last_Name is not null limit 10"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `selectQuery` | string | yes | The COQL query string to execute. Example: `select id, Last_Name from Contacts where Last_Name is not null limit 10`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bigin by Zoho CRM API returns.

## Native endpoint

Through the native Bigin by Zoho CRM API, this operation is `POST /coql` (base URL `{{credentials.accessTokenRequest.api_domain}}/bigin/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-coql-query.md) for the provider-specific parameters and requirements.

