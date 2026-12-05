# Fleetworthy: Search People



```
GET https://connect.mindcloud.co/v1/universal/fleetworthy/latest/actions/search-people
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Fleetworthy `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/fleetworthy/latest/actions/search-people?connectionId=$CONNECTION_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0'
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/fleetworthy/latest/actions/search-people?${params}`, {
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
| `stringSearch` | string | no | Search by a person's identifying text. |
| `entitySearch[]` | array<string> | no | Limit the search to Fleetworthy location IDs. Default: `[]`. |
| `isActive` | boolean | no | Enabled searches active people. Disabled searches inactive people. Historical migration records may be inactive. Default: `true`. |
| `sortBy[]` | array<string> | no | Default: `[]`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `advancedFilter` | object | no | Optional Fleetworthy person filter object, such as firstName, lastName, email, or SocialSecurityNumberLastFour. |
| `advancedFilter.personNumber` | string | no | Fleetworthy person number. Preserve leading zeros, for example 000114092. |
| `advancedFilter.firstName` | string | no | Match the person's first name. |
| `advancedFilter.lastName` | string | no | Match the person's last name. |
| `sortDesc[]` | array | no | Sort directions corresponding to Sort By. Leave empty when no sorting is requested. Default: `[]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "firstName": "Ava",
      "isActive": true,
      "jobClassName": "Ava Chen",
      "lastChangedDate": "string",
      "lastName": "Chen",
      "licenseNumber": "string",
      "licenseState": "string",
      "locationId": "string",
      "locationName": "Ava Chen",
      "needsAttention": 1,
      "personDisplayId": "string",
      "personId": "string",
      "personNumber": "string",
      "personStatusChangeDate": "string",
      "personStatusName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `firstName` | string |  |
| `isActive` | boolean |  |
| `jobClassName` | string |  |
| `lastChangedDate` | string |  |
| `lastName` | string |  |
| `licenseNumber` | string |  |
| `licenseState` | string |  |
| `locationId` | string |  |
| `locationName` | string |  |
| `needsAttention` | number |  |
| `personDisplayId` | string |  |
| `personId` | string |  |
| `personNumber` | string |  |
| `personStatusChangeDate` | string |  |
| `personStatusName` | string |  |

## Native endpoint

Through the native Fleetworthy API, this operation is `POST /people-bulk/search` (base URL `https://apis.fleetworthy.com/compliance-api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-people.md) for the provider-specific parameters and requirements.

