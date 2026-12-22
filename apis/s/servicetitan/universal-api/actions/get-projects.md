# ServiceTitan: Get Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | no |  |
| `locationId` | string | no |  |
| `projectTypeId` | string | no |  |
| `jobId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "number": "string",
      "name": "Ava Chen",
      "summary": "string",
      "status": "string",
      "statusId": 1,
      "subStatus": "string",
      "subStatusId": 1,
      "customerId": 1,
      "locationId": 1,
      "projectTypeId": 1,
      "projectManagerIds": [
        1
      ],
      "businessUnitIds": [
        1
      ],
      "startDate": "string",
      "targetCompletionDate": "string",
      "actualCompletionDate": "string",
      "contractStartDate": "string",
      "modifiedOn": "string",
      "createdOn": "string",
      "customFields": [
        {}
      ],
      "externalData": {},
      "jobIds": [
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
| `id` | number |  |
| `number` | string |  |
| `name` | string |  |
| `summary` | string |  |
| `status` | string |  |
| `statusId` | number |  |
| `subStatus` | string |  |
| `subStatusId` | number |  |
| `customerId` | number |  |
| `locationId` | number |  |
| `projectTypeId` | number |  |
| `projectManagerIds` | array<number> |  |
| `businessUnitIds` | array<number> |  |
| `startDate` | string |  |
| `targetCompletionDate` | string |  |
| `actualCompletionDate` | string |  |
| `contractStartDate` | string |  |
| `modifiedOn` | string |  |
| `createdOn` | string |  |
| `customFields` | array<object> |  |
| `externalData` | object |  |
| `jobIds` | array<number> |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET /jpm/v2/tenant/{{credentials.tenant}}/projects` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-projects.md) for the provider-specific parameters and requirements.

