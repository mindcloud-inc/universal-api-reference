# ProjectManager: Retrieve Workspaces

Retrieves workspaces from ProjectManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProjectManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-workspaces/run', {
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
      "businessUserId": "string",
      "color": "string",
      "company": "string",
      "customerId": "string",
      "customProductDomain": "string",
      "id": "string",
      "isInviteAccepted": true,
      "isOwner": true,
      "isPaid": true,
      "organizationId": "string",
      "registerDate": "string",
      "roleName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessUserId` | string |  |
| `color` | string |  |
| `company` | string |  |
| `customerId` | string |  |
| `customProductDomain` | string |  |
| `id` | string |  |
| `isInviteAccepted` | boolean |  |
| `isOwner` | boolean |  |
| `isPaid` | boolean |  |
| `organizationId` | string |  |
| `registerDate` | string |  |
| `roleName` | string |  |

## Native endpoint

Through the native ProjectManager API, this operation is `GET /api/data/workspaces` (base URL `https://api.projectmanager.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-workspaces.md) for the provider-specific parameters and requirements.

