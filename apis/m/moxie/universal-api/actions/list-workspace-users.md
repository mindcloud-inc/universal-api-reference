# Moxie: List Workspace Users

Retrieves workspace users from Moxie.

```
POST https://connect.mindcloud.co/v2/universal/apps/moxie/actions/list-workspace-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moxie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moxie/actions/list-workspace-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moxie/actions/list-workspace-users/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "user": {
        "email": "ava@example.com",
        "firstName": "Ava",
        "lastName": "Chen",
        "phoneVerified": true,
        "pricingVersion": 1,
        "uploadedPicture": true,
        "userAccounts": [
          {
            "account": {
              "accountId": 1,
              "accountName": "Ava Chen",
              "disabled": true,
              "free": true,
              "inTrial": true,
              "ltd": true,
              "paid": true,
              "pod": {
                "podId": "string",
                "podUrl": "https://example.com"
              },
              "pricingVersion": 1,
              "restricted": true,
              "sampleMode": true,
              "starter": true,
              "subscriptionProvider": "string",
              "subscriptionState": "string",
              "subscriptionType": "string",
              "trialEndsAt": "2026-05-07T12:00:00.000Z"
            },
            "userType": "string"
          }
        ],
        "userId": 1,
        "uuid": "string"
      },
      "userType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `user.email` | string |  |
| `user.firstName` | string |  |
| `user.lastName` | string |  |
| `user.phoneVerified` | boolean |  |
| `user.pricingVersion` | number |  |
| `user.uploadedPicture` | boolean |  |
| `user.userAccounts[].account.accountId` | number |  |
| `user.userAccounts[].account.accountName` | string |  |
| `user.userAccounts[].account.disabled` | boolean |  |
| `user.userAccounts[].account.free` | boolean |  |
| `user.userAccounts[].account.inTrial` | boolean |  |
| `user.userAccounts[].account.ltd` | boolean |  |
| `user.userAccounts[].account.paid` | boolean |  |
| `user.userAccounts[].account.pod.podId` | string |  |
| `user.userAccounts[].account.pod.podUrl` | string |  |
| `user.userAccounts[].account.pricingVersion` | number |  |
| `user.userAccounts[].account.restricted` | boolean |  |
| `user.userAccounts[].account.sampleMode` | boolean |  |
| `user.userAccounts[].account.starter` | boolean |  |
| `user.userAccounts[].account.subscriptionProvider` | string |  |
| `user.userAccounts[].account.subscriptionState` | string |  |
| `user.userAccounts[].account.subscriptionType` | string |  |
| `user.userAccounts[].account.trialEndsAt` | date |  |
| `user.userAccounts[].userType` | string |  |
| `user.userId` | number |  |
| `user.uuid` | string |  |
| `userType` | string |  |

## Native endpoint

Through the native Moxie API, this operation is `GET /action/users/list` (base URL `https://pod01.withmoxie.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspace-users.md) for the provider-specific parameters and requirements.

