# FuseDesk: Search Cases

Finds cases in FuseDesk by matching search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/fuseDesk/actions/search-cases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FuseDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fuseDesk/actions/search-cases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fuseDesk/actions/search-cases/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | no |  |
| `contactId` | string | no |  |
| `contactUuid` | string | no |  |
| `createdByRep` | string | no |  |
| `dateAssigned` | string | no |  |
| `dateClosed` | string | no |  |
| `dateFirstResponse` | string | no |  |
| `dateOpened` | string | no |  |
| `dateUpdated` | string | no |  |
| `departmentId` | string | no |  |
| `email` | string | no |  |
| `from` | string | no |  |
| `limit` | string | no |  |
| `offset` | string | no |  |
| `orderBy` | string | no |  |
| `repId` | string | no |  |
| `status` | string | no |  |
| `subject` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "caseid": 1,
      "casenumber": "string",
      "contactUuid": "string",
      "departmentid": 1,
      "details": "string",
      "id": 1,
      "isArchived": true,
      "status": "string",
      "summary": "string",
      "tags": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `caseid` | number |  |
| `casenumber` | string |  |
| `contactUuid` | string |  |
| `departmentid` | number |  |
| `details` | string |  |
| `id` | number |  |
| `isArchived` | boolean |  |
| `status` | string |  |
| `summary` | string |  |
| `tags` | array<number> |  |

## Native endpoint

Through the native FuseDesk API, this operation is `GET /api/v1/cases` (base URL `https://{{credentials.appName}}.fusedesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-cases.md) for the provider-specific parameters and requirements.

