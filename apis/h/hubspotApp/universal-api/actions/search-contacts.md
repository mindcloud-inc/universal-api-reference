# HubSpot: Search Contacts

Finds contacts in HubSpot.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/search-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | The text to search across default searchable contact properties. |
| `emailContains` | string | no | Filter contacts whose email contains this value. For a domain, enter @mindcloud.co; the action sends HubSpot an email CONTAINS_TOKEN filter with the correct wildcard format. Example: `@mindcloud.co`. |
| `filterPropertyName` | list<string> | no | Choose any contact property to filter search results by. |
| `filterOperator` | list | no | Choose how to compare the selected contact property to the filter value. One of: `CONTAINS_TOKEN`, `EQ`, `GT`, `GTE`, `HAS_PROPERTY`, `LT`, `LTE`, `NEQ`, `NOT_CONTAINS_TOKEN`, `NOT_HAS_PROPERTY`. Default: `EQ`. |
| `filterValue` | string | no | Enter the value to search for in the selected contact property. Example: `Alice`. |
| `properties` | list<string> | no | Select the contact properties to include in the response. Accepts multiple values as an array. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterGroups[].filters[]` | array<object> | no | Raw HubSpot filter group filters for advanced searches. Use these when you need multiple filters, AND/OR groups, IN/NOT_IN, or BETWEEN filtering. |
| `filterGroups[].filters[].propertyName` | list<string> | no | The HubSpot contact property name for an advanced raw filter. |
| `filterGroups[].filters[].operator` | list | no | The HubSpot search operator for an advanced raw filter. One of: `BETWEEN`, `CONTAINS_TOKEN`, `EQ`, `GT`, `GTE`, `HAS_PROPERTY`, `IN`, `LT`, `LTE`, `NEQ`, `NOT_CONTAINS_TOKEN`, `NOT_HAS_PROPERTY`, `NOT_IN`. |
| `filterGroups[].filters[].value` | string | no | The primary comparison value for an advanced raw filter. Required for operators such as EQ, CONTAINS_TOKEN, and the lower bound of BETWEEN. |
| `filterGroups[].filters[].values[]` | array<string> | no | Multiple values for IN or NOT_IN advanced filters. |
| `filterGroups[].filters[].highValue` | string | no | The upper bound for BETWEEN advanced filters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "properties": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the contact is archived. |
| `createdAt` | date | When the contact was created. |
| `id` | string | The contact record ID. |
| `properties` | object | The returned contact properties. |
| `updatedAt` | date | When the contact was last updated. |
| `url` | string | The HubSpot record URL. |

## Native endpoint

Through the native HubSpot API, this operation is `POST crm/v3/objects/contacts/search` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

