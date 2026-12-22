# Extensiv 3PL Warehouse: List Facilities

Retrieves facilities from Extensiv 3PL Warehouse.

```
GET https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-facilities
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-facilities?connectionId=$CONNECTION_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0'
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-facilities?${params}`, {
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
| `customerId` | number | no | Optional customer identifier used to limit facilities. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rql` | string | no | Optional Extensiv RQL expression for server-side filtering. |
| `withDeactivateLinks` | boolean | no | Whether facility deactivate links should be included. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "deactivated": true,
      "facilityId": 1,
      "name": "Ava Chen",
      "timeZoneIdentifier": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Facility code. |
| `deactivated` | boolean | Whether the facility is deactivated. |
| `facilityId` | number | Facility identifier. |
| `name` | string | Facility name. |
| `timeZoneIdentifier` | object | Facility time zone identifier. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /properties/facilities` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-facilities.md) for the provider-specific parameters and requirements.

