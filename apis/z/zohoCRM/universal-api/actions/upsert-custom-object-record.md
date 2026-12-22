# Zoho CRM: Upsert Custom Object Record



```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/upsert-custom-object-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/upsert-custom-object-record/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/upsert-custom-object-record/run', {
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
| `moduleApiName` | list<string> | yes | Select the exact Zoho API name. Discovery includes standard modules too; custom modules have generatedType=custom. |
| `data[]` | array<object> | yes | One record object using exact Zoho field API names. Include all mandatory module and layout fields. Custom fields are accepted. |
| `duplicateCheckFields[]` | array<string> | no | Exact API names of unique fields in matching priority order. A match updates; no match inserts. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trigger[]` | array<string> | no | Optional Zoho automation names. Supply an empty array to suppress workflow triggers. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Zoho CRM API returns.

## Native endpoint

Through the native Zoho CRM API, this operation is `POST /:moduleApiName/upsert` (base URL `{{credentials.accessTokenRequest.api_domain}}/crm/v8`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-custom-object-record.md) for the provider-specific parameters and requirements.

