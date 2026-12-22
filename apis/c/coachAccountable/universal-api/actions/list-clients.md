# CoachAccountable: List Clients

Retrieves clients from CoachAccountable.

```
POST https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoachAccountable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-clients/run', {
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
| `includeInactive` | boolean | no | Set to true to include Clients that are currently marked inactive. Default: `false`. |
| `companyId` | number | no | Get only Clients who are belong to a given Company. Provide a zero to get clients that don't belong to any Company. |
| `sortOption` | list | no | One of: `A`, `C`. Default: `C`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address1": "string",
      "cellPhone": "string",
      "city": "string",
      "CoachID": 1,
      "CompanyID": 1,
      "companyName": "Ava Chen",
      "country": "string",
      "dateAdded": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "firstName": "Ava",
      "homePhone": "string",
      "ID": 1,
      "isActive": true,
      "isFreebie": true,
      "isRegistered": true,
      "lastLoginDate": "2026-05-07T12:00:00.000Z",
      "lastName": "Chen",
      "loginCount": 1,
      "profileExtra": "string",
      "state": "string",
      "workPhone": "string",
      "ZIP": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address1` | string |  |
| `cellPhone` | string |  |
| `city` | string |  |
| `CoachID` | number |  |
| `CompanyID` | number |  |
| `companyName` | string |  |
| `country` | string |  |
| `dateAdded` | date |  |
| `email` | string |  |
| `firstName` | string |  |
| `homePhone` | string |  |
| `ID` | number |  |
| `isActive` | boolean |  |
| `isFreebie` | boolean |  |
| `isRegistered` | boolean |  |
| `lastLoginDate` | date |  |
| `lastName` | string |  |
| `loginCount` | number |  |
| `profileExtra` | string |  |
| `state` | string |  |
| `workPhone` | string |  |
| `ZIP` | string |  |

## Native endpoint

Through the native CoachAccountable API, this operation is `POST /` (base URL `https://www.coachaccountable.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-clients.md) for the provider-specific parameters and requirements.

