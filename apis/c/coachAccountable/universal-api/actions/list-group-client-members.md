# CoachAccountable: List Group Client Members

Retrieves group client members from CoachAccountable.

```
POST https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-group-client-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoachAccountable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-group-client-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-group-client-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | number | yes | The ID of the Group whose Client Members are to be gotten. |
| `includeInactive` | boolean | no | Include Group Clients who are inactive. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientFirstName": "Ava",
      "ClientID": 1,
      "clientLastName": "Chen",
      "ID": 1,
      "isActive": true,
      "startDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientFirstName` | string |  |
| `ClientID` | number |  |
| `clientLastName` | string |  |
| `ID` | number |  |
| `isActive` | boolean |  |
| `startDate` | string |  |

## Native endpoint

Through the native CoachAccountable API, this operation is `POST /` (base URL `https://www.coachaccountable.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-group-client-members.md) for the provider-specific parameters and requirements.

