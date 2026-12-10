# HubSpot: List Property Groups

Read all existing property groups for the specified object type and HubSpot account.

```
GET https://connect.mindcloud.co/v1/universal/hubspotApp/latest/actions/list-property-groups
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a HubSpot `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/hubspotApp/latest/actions/list-property-groups?connectionId=$CONNECTION_ID&objectType=string" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "objectType": "string"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/hubspotApp/latest/actions/list-property-groups?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectType` | string | yes | The type of CRM object for which to retrieve property groups, such as 'contacts' or 'deals'. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locale` | string | no | The language locale to use for property group labels. This can help in displaying labels in the preferred language. |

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

Through the native HubSpot API, this operation is `GET crm/properties/2026-09/:objectType/groups` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-property-groups.md) for the provider-specific parameters and requirements.

