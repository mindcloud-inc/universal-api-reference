# Rossum: Retrieve Current User

Retrieves the current user from Rossum.

```
POST https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rossum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-current-user/run', {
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
      "authType": "string",
      "dateJoined": "string",
      "deleted": true,
      "email": "ava@example.com",
      "emailVerified": true,
      "firstName": "Ava",
      "groups": [
        "string"
      ],
      "id": 1,
      "isActive": true,
      "lastLogin": "string",
      "lastName": "Chen",
      "oidcId": {},
      "organization": "string",
      "phoneNumber": "string",
      "uiSettings": {
        "complexLineItems": true,
        "dashboard": {
          "workspacesSorting": "string"
        },
        "isUsingNewDashboard": true,
        "locale": "string",
        "onboardingAcknowledged": true,
        "onboardingSurvey": {
          "activeStep": "string",
          "stepsData": {
            "whatIsYourRole": {
              "selectedOptions": [
                "string"
              ]
            }
          }
        },
        "showConfidenceScore": true
      },
      "url": "https://example.com",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authType` | string |  |
| `dateJoined` | string |  |
| `deleted` | boolean |  |
| `email` | string |  |
| `emailVerified` | boolean |  |
| `firstName` | string |  |
| `groups[]` | string |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `lastLogin` | string |  |
| `lastName` | string |  |
| `oidcId` | object |  |
| `organization` | string |  |
| `phoneNumber` | string |  |
| `uiSettings.complexLineItems` | boolean |  |
| `uiSettings.dashboard.workspacesSorting` | string |  |
| `uiSettings.isUsingNewDashboard` | boolean |  |
| `uiSettings.locale` | string |  |
| `uiSettings.onboardingAcknowledged` | boolean |  |
| `uiSettings.onboardingSurvey.activeStep` | string |  |
| `uiSettings.onboardingSurvey.stepsData.whatIsYourRole.selectedOptions[]` | string |  |
| `uiSettings.showConfidenceScore` | boolean |  |
| `url` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Rossum API, this operation is `GET /auth/user` (base URL `https://mindcloud.rossum.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-current-user.md) for the provider-specific parameters and requirements.

