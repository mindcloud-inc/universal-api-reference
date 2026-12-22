# Lasso X: List Person Delta

Retrieves changed people from Lasso X since a given date.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-person-delta/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-person-delta/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "since": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-person-delta/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "since": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `since` | date | yes | Start date for delta search, e.g. 2021-02-01. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `max` | date | no | Maximum date for delta search. |
| `page_size` | number | no | Number of results to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "continuationToken": "string",
      "hasNextPage": true,
      "page": 1,
      "pageSize": 1,
      "results": [
        {
          "address": {
            "value": {
              "address1": "string",
              "postalCode": 1
            }
          },
          "firstName": "Ava",
          "lassoId": "string",
          "lastName": "Chen",
          "lastUpdated": "2026-05-07T12:00:00.000Z",
          "name": "Ava Chen",
          "type": "string",
          "unitNumber": 1
        }
      ],
      "resultsFound": 1,
      "resultsReturned": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `continuationToken` | string |  |
| `hasNextPage` | boolean |  |
| `page` | number |  |
| `pageSize` | number |  |
| `results[].address.value.address1` | string |  |
| `results[].address.value.postalCode` | number |  |
| `results[].firstName` | string |  |
| `results[].lassoId` | string |  |
| `results[].lastName` | string |  |
| `results[].lastUpdated` | date |  |
| `results[].name` | string |  |
| `results[].type` | string |  |
| `results[].unitNumber` | number |  |
| `resultsFound` | number |  |
| `resultsReturned` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /data/cvr/person/delta` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-person-delta.md) for the provider-specific parameters and requirements.

