# Qntrl: Get Custom Field Details

Retrieves custom field details from Qntrl.

```
POST https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/get-custom-field-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qntrl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/get-custom-field-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/get-custom-field-details/run', {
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
| `customfield_id` | string | no | Qntrl custom field ID. |
| `org_id` | string | no | Qntrl organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aliasName": "Ava Chen",
      "customfieldId": "string",
      "fieldTypeValue": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aliasName` | string |  |
| `customfieldId` | string |  |
| `fieldTypeValue` | string |  |

## Native endpoint

Through the native Qntrl API, this operation is `GET /[:org_id]/customfield/[:customfield_id]` (base URL `https://coreapi.qntrl.com/blueprint/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-custom-field-details.md) for the provider-specific parameters and requirements.

