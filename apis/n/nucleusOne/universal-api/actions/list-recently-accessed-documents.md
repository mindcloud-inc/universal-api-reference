# Nucleus One: List Recently Accessed Documents

Retrieves recently accessed documents from a Nucleus One organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/list-recently-accessed-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nucleus One `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/list-recently-accessed-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "Enter organizationId"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/list-recently-accessed-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "Enter organizationId"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | ID of the organization Example: `Enter organizationId`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Pagination cursor Example: `Paste a cursor from a previous response`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AccessedOn": "2026-05-07T12:00:00.000Z",
      "DocumentID": "string",
      "DocumentName": "Ava Chen",
      "ID": "string",
      "OrganizationID": "string",
      "OrganizationMemberID": "string",
      "ProjectID": "string",
      "ProjectName": "Ava Chen",
      "UniqueID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AccessedOn` | date |  |
| `DocumentID` | string |  |
| `DocumentName` | string |  |
| `ID` | string |  |
| `OrganizationID` | string |  |
| `OrganizationMemberID` | string |  |
| `ProjectID` | string |  |
| `ProjectName` | string |  |
| `UniqueID` | string |  |

## Native endpoint

Through the native Nucleus One API, this operation is `GET /organizations/:organizationId/recentlyAccessedDocuments` (base URL `https://client-api.nucleus.one/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recently-accessed-documents.md) for the provider-specific parameters and requirements.

