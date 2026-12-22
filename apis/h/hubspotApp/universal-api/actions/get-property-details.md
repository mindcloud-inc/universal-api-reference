# HubSpot: Get Property Details

Retrieves property details from HubSpot.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-property-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-property-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectType": "companies",
    "propertyName": "about_us"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-property-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectType": "companies",
      "propertyName": "about_us"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectType` | string | yes | The object type that owns the property definition, such as companies or products. Example: `companies`. |
| `propertyName` | string | yes | The internal name of the property to retrieve. Example: `about_us`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataSensitivity` | list<string> | no | The sensitivity category of the property to return. One of: `highly_sensitive`, `non_sensitive`, `sensitive`. |
| `locale` | string | no | The locale to use for returned property labels and descriptions. Example: `en`. |
| `archived` | boolean | no | Whether to return an archived property definition. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calculated": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "dataSensitivity": "string",
      "description": "string",
      "displayOrder": 1,
      "externalOptions": true,
      "fieldType": "string",
      "formField": true,
      "groupName": "Ava Chen",
      "hasUniqueValue": true,
      "hidden": true,
      "hubspotDefined": true,
      "label": "string",
      "modificationMetadata": {},
      "name": "Ava Chen",
      "options": [
        {}
      ],
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calculated` | boolean |  |
| `createdAt` | date |  |
| `dataSensitivity` | string |  |
| `description` | string |  |
| `displayOrder` | number |  |
| `externalOptions` | boolean |  |
| `fieldType` | string |  |
| `formField` | boolean |  |
| `groupName` | string |  |
| `hasUniqueValue` | boolean |  |
| `hidden` | boolean |  |
| `hubspotDefined` | boolean |  |
| `label` | string |  |
| `modificationMetadata` | object |  |
| `name` | string |  |
| `options` | array<object> |  |
| `type` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native HubSpot API, this operation is `GET crm/v3/properties/:objectType/:propertyName` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-property-details.md) for the provider-specific parameters and requirements.

