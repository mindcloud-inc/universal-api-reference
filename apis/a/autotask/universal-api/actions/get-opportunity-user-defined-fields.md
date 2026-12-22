# Autotask: Get Opportunity User-Defined Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/autotask/actions/get-opportunity-user-defined-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Autotask `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autotask/actions/get-opportunity-user-defined-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autotask/actions/get-opportunity-user-defined-fields/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultValue": "string",
      "description": "string",
      "isPickList": true,
      "isQueryable": true,
      "isReadOnly": true,
      "isReference": true,
      "isRequired": true,
      "isSupportedWebhookField": true,
      "label": "string",
      "length": 1,
      "name": "Ava Chen",
      "picklistParentValueField": "string",
      "picklistValues": [
        {}
      ],
      "referenceEntityType": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultValue` | string | Default value of the user-defined field. |
| `description` | string | Description of the user-defined field. |
| `isPickList` | boolean | Whether the user-defined field is a pick list. |
| `isQueryable` | boolean | Whether the user-defined field can be used in queries. |
| `isReadOnly` | boolean | Whether the user-defined field is read-only. |
| `isReference` | boolean | Whether the user-defined field references another entity. |
| `isRequired` | boolean | Whether the user-defined field is required. |
| `isSupportedWebhookField` | boolean | Whether the user-defined field is supported by Autotask webhooks. |
| `label` | string | Display label of the user-defined field. |
| `length` | number | Maximum length of the user-defined field value. |
| `name` | string | Internal name of the user-defined field. |
| `picklistParentValueField` | string | Parent value field for dependent pick lists. |
| `picklistValues` | array<object> | Allowed pick list values for the user-defined field. |
| `referenceEntityType` | string | Entity type referenced when the field is a reference field. |
| `type` | string | Autotask data type of the user-defined field. |

## Native endpoint

Through the native Autotask API, this operation is `GET /Opportunities/entityInformation/userDefinedFields` (base URL `https://webservices14.autotask.net/ATServicesRest/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-opportunity-user-defined-fields.md) for the provider-specific parameters and requirements.

