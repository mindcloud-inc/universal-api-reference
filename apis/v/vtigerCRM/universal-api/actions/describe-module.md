# Vtiger CRM: Describe Module

Retrieves module metadata from Vtiger CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/describe-module/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vtiger CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/describe-module/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "elementType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/describe-module/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "elementType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `elementType` | string | yes | Vtiger module name such as Contacts, Accounts, or Leads. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createable": true,
      "deleteable": true,
      "idPrefix": "string",
      "isEntity": true,
      "label": "string",
      "name": "Ava Chen",
      "retrieveable": true,
      "updateable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createable` | boolean | Whether records can be created. |
| `deleteable` | boolean | Whether records can be deleted. |
| `idPrefix` | string | Vtiger id prefix for records in this module. |
| `isEntity` | boolean | Whether the module is a standard entity module. |
| `label` | string | Module label. |
| `name` | string | Module API name. |
| `retrieveable` | boolean | Whether records can be retrieved. |
| `updateable` | boolean | Whether records can be updated. |

## Native endpoint

Through the native Vtiger CRM API, this operation is `GET /describe` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/describe-module.md) for the provider-specific parameters and requirements.

