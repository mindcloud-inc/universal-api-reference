# Zoho Projects: Get User Details

Retrieves user details from Zoho Projects.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoProjects/actions/get-user-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Projects `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoProjects/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalId": "string",
    "userRef": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoProjects/actions/get-user-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalId": "string",
      "userRef": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `portalId` | string | yes | Zoho Projects portal ID. |
| `userRef` | string | yes | Zoho Projects user ZPUID or email address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedTime": "2026-05-07T12:00:00.000Z",
      "associatedServices": [
        [
          "string"
        ]
      ],
      "budget": "string",
      "businessHours": {
        "id": "string",
        "name": "Ava Chen",
        "version": 1,
        "workingHours": [
          [
            {}
          ]
        ]
      },
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": "string",
      "isActive": true,
      "isConfirmed": true,
      "lastAccessedOn": "2026-05-07T12:00:00.000Z",
      "lastName": "Chen",
      "profile": {
        "id": "string",
        "isDefault": true,
        "name": "Ava Chen",
        "type": "string"
      },
      "role": {
        "id": "string",
        "name": "Ava Chen",
        "type": "string"
      },
      "status": "string",
      "timeOfRequest": "string",
      "updatedTime": "2026-05-07T12:00:00.000Z",
      "userType": "string",
      "zuid": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedTime` | date |  |
| `associatedServices[]` | array<string> |  |
| `budget` | string |  |
| `businessHours.id` | string |  |
| `businessHours.name` | string |  |
| `businessHours.version` | number |  |
| `businessHours.workingHours[]` | array<object> |  |
| `displayName` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `isConfirmed` | boolean |  |
| `lastAccessedOn` | date |  |
| `lastName` | string |  |
| `profile.id` | string |  |
| `profile.isDefault` | boolean |  |
| `profile.name` | string |  |
| `profile.type` | string |  |
| `role.id` | string |  |
| `role.name` | string |  |
| `role.type` | string |  |
| `status` | string |  |
| `timeOfRequest` | string |  |
| `updatedTime` | date |  |
| `userType` | string |  |
| `zuid` | number |  |

## Native endpoint

Through the native Zoho Projects API, this operation is `GET /portal/[:PORTALID]/users/[:USERREF]` (base URL `https://projectsapi.zoho.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-details.md) for the provider-specific parameters and requirements.

