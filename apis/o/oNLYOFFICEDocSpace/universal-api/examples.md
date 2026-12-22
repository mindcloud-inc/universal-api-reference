# ONLYOFFICE DocSpace Universal API Examples

These examples use the MindCloud API key and ONLYOFFICE DocSpace connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get My Profile

Retrieves your profile from ONLYOFFICE DocSpace.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oNLYOFFICEDocSpace/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oNLYOFFICEDocSpace/actions/get-my-profile/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "activationStatus": 1,
      "avatar": "string",
      "avatarMax": "string",
      "avatarMedium": "string",
      "avatarOriginal": "string",
      "avatarSmall": "string",
      "department": "string",
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "firstName": "Ava",
      "hasAvatar": true,
      "hasPersonalFolder": true,
      "id": "string",
      "isAdmin": true,
      "isAnonim": true,
      "isCollaborator": true,
      "isLDAP": true,
      "isOwner": true,
      "isRoomAdmin": true,
      "isSSO": true,
      "isVisitor": true,
      "lastName": "Chen",
      "loginEventId": 1,
      "mobilePhoneActivationStatus": 1,
      "profileUrl": "https://example.com",
      "registrationDate": "2026-05-07T12:00:00.000Z",
      "status": 1,
      "theme": "string",
      "userName": "Ava Chen",
      "workFrom": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [Get My Profile action reference](actions/get-my-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/oNLYOFFICEDocSpace/latest/actions/get-my-profile).
