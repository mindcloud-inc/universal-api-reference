# HubSpot: Create a Property Group

Create and return a copy of a new property group.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/create-a-property-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/create-a-property-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectType": "string",
    "label": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/create-a-property-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectType": "string",
      "label": "string",
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectType` | string | yes | The type of object for which the property group is being created, such as contacts, companies, or deals. |
| `label` | string | yes | A human-readable label that will be shown in HubSpot. |
| `name` | string | yes | The internal property group name, which must be used when referencing the property group via the API. |
| `displayOrder` | number | no | Property groups are displayed in order starting with the lowest positive integer value. Values of -1 will cause the property group to be displayed after any positive values. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "displayOrder": 1,
      "label": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `displayOrder` | number |  |
| `label` | string |  |
| `name` | string |  |

## Native endpoint

Through the native HubSpot API, this operation is `POST crm/properties/2026-09/:objectType/groups` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-a-property-group.md) for the provider-specific parameters and requirements.

