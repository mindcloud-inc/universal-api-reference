# ShareFile: Get User



```
POST https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShareFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ShareFile user identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CanCreateFolders": true,
      "CanManageUsers": true,
      "CanUseFileBox": true,
      "Company": "string",
      "Domain": "string",
      "Email": "ava@example.com",
      "Emails": [
        "ava@example.com"
      ],
      "FirstName": "Ava",
      "FullName": "Ava Chen",
      "Id": "string",
      "IsAdministrator": true,
      "LastName": "Chen",
      "odata": {
        "metadata": "string",
        "type": "string"
      },
      "Roles": [
        "string"
      ],
      "url": "https://example.com",
      "Username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CanCreateFolders` | boolean | Whether the returned user can create folders. |
| `CanManageUsers` | boolean | Whether the returned user can manage users. |
| `CanUseFileBox` | boolean | Whether the returned user can use File Box. |
| `Company` | string | The ShareFile company name. |
| `Domain` | string | The ShareFile domain. |
| `Email` | string | The primary email address. |
| `Emails` | array<string> | The user email addresses. |
| `FirstName` | string | The user first name. |
| `FullName` | string | The user full name. |
| `Id` | string | The ShareFile user identifier. |
| `IsAdministrator` | boolean | Whether the returned user is an administrator. |
| `LastName` | string | The user last name. |
| `odata.metadata` | string | The OData metadata URL for the returned user. |
| `odata.type` | string | The OData type for the returned user. |
| `Roles` | array<string> | The user roles. |
| `url` | string | The API URL for the returned user resource. |
| `Username` | string | The ShareFile username. |

## Native endpoint

Through the native ShareFile API, this operation is `GET /Users({{id}})` (base URL `https://{{credentials.accessTokenRequest.subdomain}}.{{credentials.accessTokenRequest.apicp}}/sf/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

