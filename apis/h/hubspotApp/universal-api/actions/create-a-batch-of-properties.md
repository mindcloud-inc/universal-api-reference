# HubSpot: Batch Create Properties

Create a batch of properties using the same rules as when creating an individual property.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/create-a-batch-of-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/create-a-batch-of-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/create-a-batch-of-properties/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectType` | string | yes | The type of CRM object for which the properties are being created, such as contacts, companies, or deals. |
| `inputs[].fieldType` | list<string> | no | *required* Controls how the property appears in HubSpot. Available options: booleancheckbox, calculation_equation, checkbox, date, file, html, number, phonenumber, radio, select, text, textarea |
| `inputs[].options[].displayOrder` | number | no | Options are shown in order starting with the lowest positive integer value. Values of -1 will cause the option to be displayed after any positive values. |
| `inputs[]` | array<object> | no | *required* An array of `PropertyCreate` objects, each representing a property to be created. This field is required. |
| `inputs[].groupName` | list<string> | no | *required* The name of the property group the property belongs to. |
| `inputs[].options[].hidden` | boolean | no | Hidden options won't be shown in HubSpot. |
| `inputs[].label` | string | no | A human-readable property label that will be shown in HubSpot. |
| `inputs[].options[].label` | string | no | A human-readable option label that will be shown in HubSpot. |
| `inputs[].name` | string | no | *required* The internal property name, which must be used when referencing the property via the API. |
| `inputs[].options[].value` | string | no | The internal value of the option, which must be used when setting the property value through the API. |
| `inputs[].options[].description` | string | no | (optional) A description of the option. |
| `inputs[].type` | list<string> | no | *required* The data type of the property. Available options: bool, date, datetime, enumeration, number, phone_number, string |
| `inputs[].calculationFormula` | string | no | Represents a formula that is used to compute a calculated property. |
| `inputs[].currencyPropertyName` | string | no | A string representing the name of the currency property. |
| `inputs[].dataSensitivity` | list<string> | no | Indicates the sensitivity level of the property, with options: highly_sensitive, non_sensitive, or sensitive. |
| `inputs[].description` | string | no | A description of the property that will be shown as help text in HubSpot. |
| `inputs[].displayOrder` | number | no | Properties are displayed in order starting with the lowest positive integer value. Values of -1 will cause the property to be displayed after any positive values. |
| `inputs[].externalOptions` | boolean | no | Applicable only for 'enumeration' type properties. Should be set to `true` in conjunction with a 'referencedObjectType' of `OWNER`. Otherwise `false`. |
| `inputs[].formField` | boolean | no | Whether or not the property can be used in a HubSpot form. |
| `inputs[].hasUniqueValue` | boolean | no | Whether or not the property's value must be unique. Once set, this can't be changed. |
| `inputs[].hidden` | boolean | no | If `true`, the property won't be visible and can't be used in HubSpot. |
| `inputs[].numberDisplayHint` | list<string> | no | A string providing a hint on how to display numbers. Valid values include: 'unformatted', 'formatted', 'currency', 'percentage', 'duration', 'probability'. |
| `inputs[].options[]` | array | no | A list of valid options for the property. This field is required for enumerated properties. |
| `inputs[].referencedObjectType` | string | no | Should be set to 'OWNER' when 'externalOptions' is `true`, which causes the property to dynamically pull option values from the current HubSpot users. |
| `inputs[].showCurrencySymbol` | boolean | no | A boolean indicating whether to show the currency symbol for currency fields. |
| `inputs[].textDisplayHint` | list<string> | no | A string providing a hint on how to display text. Valid values include 'unformatted_single_line', 'multi_line', 'email', 'phone_number', 'domain_name', 'ip_address', 'physical_address', 'postal_code'. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native HubSpot API returns.

## Native endpoint

Through the native HubSpot API, this operation is `POST crm/properties/2026-09/:objectType/batch/create` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-a-batch-of-properties.md) for the provider-specific parameters and requirements.

