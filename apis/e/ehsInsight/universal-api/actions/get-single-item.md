# EHS Insight: Get Single Item



```
POST https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/get-single-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EHS Insight `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/get-single-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "rowuid": "26686a13-5b64-4b0d-9376-91f36cb728ff",
    "entityName": "UserContact"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/get-single-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "rowuid": "26686a13-5b64-4b0d-9376-91f36cb728ff",
      "entityName": "UserContact"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rowuid` | string | yes | Default: `26686a13-5b64-4b0d-9376-91f36cb728ff`. |
| `entityName` | string | yes | Default: `UserContact`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rowUID": "string",
      "changeToken": "string",
      "createdDtm": "string",
      "updatedDtm": "string",
      "userContactNumber": "string",
      "userContactType": "string",
      "inviteSent": 1,
      "fullName": "Ava Chen",
      "userContactPhoto": "string",
      "userContactPhotoAttachmentUID": "string",
      "userContactPhotoContentType": "string",
      "userContactPhotoFileSize": "string",
      "language": "string",
      "languageOther": "string",
      "uIMode": "string",
      "uIModeOther": "string",
      "isEnabled": 1,
      "firstName": "Ava",
      "lastName": "Chen",
      "gender": "string",
      "genderOther": "string",
      "birthDate": "string",
      "homeAddress": "string",
      "homeCity": "string",
      "homeState": "string",
      "homeZip": "string",
      "phoneNumber": "string",
      "businessEntity": "string",
      "position": "string",
      "positionOther": "string",
      "employer": "string",
      "employerOther": "string",
      "supervisor": "string",
      "employeeID": "string",
      "hireDate": "string",
      "positionStartDate": "string",
      "industryStartDate": "string",
      "authProvider": "string",
      "authProviderOther": "string",
      "username": "Ava Chen",
      "emailAddress": "ava@example.com",
      "mobilePhoneNumber": "string",
      "roleAssignmentType": "string",
      "userContactPhotoPreviousVersions": [
        {}
      ],
      "trainingGroup": [
        {}
      ],
      "securityGroups": [
        {}
      ],
      "userRoles": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rowUID` | string |  |
| `changeToken` | string |  |
| `createdDtm` | string |  |
| `updatedDtm` | string |  |
| `userContactNumber` | string |  |
| `userContactType` | string |  |
| `inviteSent` | number |  |
| `fullName` | string |  |
| `userContactPhoto` | string |  |
| `userContactPhotoAttachmentUID` | string |  |
| `userContactPhotoContentType` | string |  |
| `userContactPhotoFileSize` | string |  |
| `language` | string |  |
| `languageOther` | string |  |
| `uIMode` | string |  |
| `uIModeOther` | string |  |
| `isEnabled` | number |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `gender` | string |  |
| `genderOther` | string |  |
| `birthDate` | string |  |
| `homeAddress` | string |  |
| `homeCity` | string |  |
| `homeState` | string |  |
| `homeZip` | string |  |
| `phoneNumber` | string |  |
| `businessEntity` | string |  |
| `position` | string |  |
| `positionOther` | string |  |
| `employer` | string |  |
| `employerOther` | string |  |
| `supervisor` | string |  |
| `employeeID` | string |  |
| `hireDate` | string |  |
| `positionStartDate` | string |  |
| `industryStartDate` | string |  |
| `authProvider` | string |  |
| `authProviderOther` | string |  |
| `username` | string |  |
| `emailAddress` | string |  |
| `mobilePhoneNumber` | string |  |
| `roleAssignmentType` | string |  |
| `userContactPhotoPreviousVersions` | array<object> |  |
| `trainingGroup` | array<object> |  |
| `securityGroups` | array<object> |  |
| `userRoles` | array<object> |  |

## Native endpoint

Through the native EHS Insight API, this operation is `GET /v4/entity/:entityName/fetch/:rowuid` (base URL `https://{{credentials.companyName}}.ehsinsight.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-single-item.md) for the provider-specific parameters and requirements.

