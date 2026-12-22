# Microsoft Power BI: List Workspace Users



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/list-workspace-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/list-workspace-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/list-workspace-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The workspace ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "displayName": "Ava Chen",
      "emailAddress": "ava@example.com",
      "graphId": "string",
      "groupUserAccessRight": "string",
      "identifier": "string",
      "principalType": "string",
      "userType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayName` | string | Display name of the principal. |
| `emailAddress` | string | Email address of the user. |
| `graphId` | string | Identifier of the principal in Microsoft Graph. |
| `groupUserAccessRight` | string | The access right that the principal has on the workspace. |
| `identifier` | string | Identifier of the principal. |
| `principalType` | string | The principal type. |
| `userType` | string | Type of the user. |

## Native endpoint

Through the native Microsoft Power BI API, this operation is `GET groups/[:groupId]/users` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspace-users.md) for the provider-specific parameters and requirements.

