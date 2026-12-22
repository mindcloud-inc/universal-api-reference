# Workiz: List Jobs

Finds jobs in Workiz by filter criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/workiz/actions/list-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Workiz `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workiz/actions/list-jobs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workiz/actions/list-jobs/run', {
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
| `onlyOpen` | boolean | no | Only list open jobs, excluding done and canceled statuses. |
| `startDate` | string | no | The date range start in yyyy-MM-dd format. |
| `status[]` | array<string> | no | Array of statuses to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "city": "string",
      "clientId": 1,
      "comments": "string",
      "company": "string",
      "country": "string",
      "createdDate": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "itemCost": 1,
      "jobAmountDue": 1,
      "jobDateTime": "string",
      "jobEndDateTime": "string",
      "jobNotes": "string",
      "jobSource": "string",
      "jobTotalPrice": 1,
      "jobType": "string",
      "lastName": "Chen",
      "lastStatusUpdate": "string",
      "latitude": 1,
      "lineItems": [
        "string"
      ],
      "locationId": 1,
      "locationKey": "string",
      "longitude": 1,
      "paymentDueDate": "string",
      "phone": "string",
      "phoneExt": "string",
      "postalCode": "string",
      "secondPhone": "string",
      "secondPhoneExt": "string",
      "serialId": 1,
      "state": "string",
      "status": "string",
      "subStatus": "string",
      "subTotal": 1,
      "tags": "string",
      "team": [
        "string"
      ],
      "techCost": 1,
      "unit": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `city` | string |  |
| `clientId` | number |  |
| `comments` | string |  |
| `company` | string |  |
| `country` | string |  |
| `createdDate` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `itemCost` | number |  |
| `jobAmountDue` | number |  |
| `jobDateTime` | string |  |
| `jobEndDateTime` | string |  |
| `jobNotes` | string |  |
| `jobSource` | string |  |
| `jobTotalPrice` | number |  |
| `jobType` | string |  |
| `lastName` | string |  |
| `lastStatusUpdate` | string |  |
| `latitude` | number |  |
| `lineItems` | array |  |
| `locationId` | number |  |
| `locationKey` | string |  |
| `longitude` | number |  |
| `paymentDueDate` | string |  |
| `phone` | string |  |
| `phoneExt` | string |  |
| `postalCode` | string |  |
| `secondPhone` | string |  |
| `secondPhoneExt` | string |  |
| `serialId` | number |  |
| `state` | string |  |
| `status` | string |  |
| `subStatus` | string |  |
| `subTotal` | number |  |
| `tags` | string |  |
| `team` | array |  |
| `techCost` | number |  |
| `unit` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Workiz API, this operation is `GET /job/all/` (base URL `https://api.workiz.com/api/v1/{{credentials.apiKey}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-jobs.md) for the provider-specific parameters and requirements.

