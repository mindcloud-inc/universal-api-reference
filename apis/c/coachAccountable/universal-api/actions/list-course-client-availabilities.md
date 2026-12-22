# CoachAccountable: List Course Client Availabilities

Retrieves course client availabilities from CoachAccountable.

```
POST https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-course-client-availabilities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoachAccountable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-course-client-availabilities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-course-client-availabilities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | number | yes | ID of the Client for whom Course Availabilities are to be gotten. |
| `includeUsed` | boolean | no | Include Course Availabilities which have already been used. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientFirstName": "Ava",
      "ClientID": 1,
      "clientLastName": "Chen",
      "CourseID": 1,
      "courseName": "Ava Chen",
      "dateAdded": "2026-05-07T12:00:00.000Z",
      "dateAvailable": "2026-05-07T12:00:00.000Z",
      "dateUsed": "2026-05-07T12:00:00.000Z",
      "ID": 1,
      "isUsed": true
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
| `CourseID` | number |  |
| `courseName` | string |  |
| `dateAdded` | date |  |
| `dateAvailable` | date |  |
| `dateUsed` | date |  |
| `ID` | number |  |
| `isUsed` | boolean |  |

## Native endpoint

Through the native CoachAccountable API, this operation is `POST /` (base URL `https://www.coachaccountable.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-course-client-availabilities.md) for the provider-specific parameters and requirements.

