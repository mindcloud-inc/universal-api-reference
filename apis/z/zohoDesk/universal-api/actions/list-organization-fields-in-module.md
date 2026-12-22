# Zoho Desk: List Organization Fields In Module



```
POST https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-organization-fields-in-module/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Desk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-organization-fields-in-module/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "module": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-organization-fields-in-module/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "module": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `departmentId` | string | no | Optional department ID used when fetching module-specific organization fields. |
| `module` | string | yes | The Zoho Desk module name, such as tickets, contacts, or accounts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowedValues": [
        {}
      ],
      "apiName": "Ava Chen",
      "displayLabel": "string",
      "i18NLabel": "string",
      "id": "string",
      "isCustomField": true,
      "isEncryptedField": true,
      "isMandatory": true,
      "lookup": {},
      "maxLength": 1,
      "name": "Ava Chen",
      "showToHelpCenter": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowedValues` | array<object> |  |
| `apiName` | string |  |
| `displayLabel` | string |  |
| `i18NLabel` | string |  |
| `id` | string |  |
| `isCustomField` | boolean |  |
| `isEncryptedField` | boolean |  |
| `isMandatory` | boolean |  |
| `lookup` | object |  |
| `maxLength` | number |  |
| `name` | string |  |
| `showToHelpCenter` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Zoho Desk API, this operation is `GET /organizationFields` (base URL `https://desk.zoho.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organization-fields-in-module.md) for the provider-specific parameters and requirements.

