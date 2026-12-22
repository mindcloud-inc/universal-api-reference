# Zoho Recruit: List Fields

Retrieves field metadata from Zoho Recruit.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/list-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Recruit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/list-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moduleApiName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/list-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "moduleApiName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `moduleApiName` | string | yes | The Zoho Recruit module API name whose fields you want to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiName": "Ava Chen",
      "customField": true,
      "dataType": "string",
      "defaultValue": "string",
      "displayLabel": "string",
      "fieldLabel": "string",
      "fieldReadOnly": true,
      "id": "string",
      "jsonType": "string",
      "length": 1,
      "lookup": {},
      "pickListValues": [
        {}
      ],
      "readOnly": true,
      "required": true,
      "systemMandatory": true,
      "viewType": {},
      "visible": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiName` | string |  |
| `customField` | boolean |  |
| `dataType` | string |  |
| `defaultValue` | string |  |
| `displayLabel` | string |  |
| `fieldLabel` | string |  |
| `fieldReadOnly` | boolean |  |
| `id` | string |  |
| `jsonType` | string |  |
| `length` | number |  |
| `lookup` | object |  |
| `pickListValues` | array<object> |  |
| `readOnly` | boolean |  |
| `required` | boolean |  |
| `systemMandatory` | boolean |  |
| `viewType` | object |  |
| `visible` | boolean |  |

## Native endpoint

Through the native Zoho Recruit API, this operation is `GET /settings/fields` (base URL `https://recruit.zoho.com/recruit/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fields.md) for the provider-specific parameters and requirements.

