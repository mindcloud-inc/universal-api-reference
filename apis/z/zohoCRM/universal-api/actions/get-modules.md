# Zoho CRM: Get Modules

Retrieves available modules from Zoho CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/get-modules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/get-modules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/get-modules/run', {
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
| `status` | list | no | Module visibility status filter. One of: `not_included_in_conversion`, `scheduled_for_deletion`, `visible`, `visible_in_convert`. Example: `visible`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiName": "Ava Chen",
      "creatable": true,
      "editable": true,
      "id": "string",
      "moduleName": "Ava Chen",
      "singularLabel": "string",
      "status": "string",
      "viewable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiName` | string | Zoho CRM module API name. |
| `creatable` | boolean | Whether records can be created in the module. |
| `editable` | boolean | Whether records can be edited in the module. |
| `id` | string | Zoho CRM module ID. |
| `moduleName` | string | Zoho CRM internal module name. |
| `singularLabel` | string | Human-readable singular module label. |
| `status` | string | Module status. |
| `viewable` | boolean | Whether the module is viewable. |

## Native endpoint

Through the native Zoho CRM API, this operation is `GET /settings/modules` (base URL `{{credentials.accessTokenRequest.api_domain}}/crm/v8`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-modules.md) for the provider-specific parameters and requirements.

