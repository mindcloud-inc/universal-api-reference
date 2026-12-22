# Rossum Universal API Examples

These examples use the MindCloud API key and Rossum connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Current User

Retrieves the current user from Rossum.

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

Example response:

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

See the full [Retrieve Current User action reference](actions/retrieve-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rossum/latest/actions/retrieve-current-user).

## Assign Annotation

Assigns assignees to an annotation in Rossum.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rossum/actions/assign-annotation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "annotations[]": [
      "string"
    ],
    "assignees[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rossum/actions/assign-annotation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "annotations[]": ["string"],
      "assignees[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Assign Annotation action reference](actions/assign-annotation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rossum/latest/actions/assign-annotation).
