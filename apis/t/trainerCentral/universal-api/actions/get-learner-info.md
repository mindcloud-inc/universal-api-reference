# TrainerCentral: Get Learner Info

Retrieves learner info from signup forms in TrainerCentral.

```
POST https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/get-learner-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrainerCentral `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/get-learner-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com",
    "fetchSignupData": "true"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/get-learner-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com",
      "fetchSignupData": "true"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The learner email address to fetch. |
| `fetchSignupData` | boolean | yes | Set true to include signup form field data with the master fields. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "emailId": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "orgMemberId": "string",
      "status": "string",
      "userFirstName": "Ava",
      "userLastName": "Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `emailId` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `orgMemberId` | string |  |
| `status` | string |  |
| `userFirstName` | string |  |
| `userLastName` | string |  |

## Native endpoint

Through the native TrainerCentral API, this operation is `GET /fetchuserdetails.json` (base URL `{{credentials.academyUrl}}/api/v4/{{credentials.orgId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-learner-info.md) for the provider-specific parameters and requirements.

