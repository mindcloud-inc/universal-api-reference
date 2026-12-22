# Mona AI: Get Job Offers

Retrieves job offers from Mona AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-job-offers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mona AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-job-offers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-job-offers/run', {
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
| `filters` | object | no | Optional job-offer filters such as status, department, and location. |
| `limit` | number | no | Maximum job offers to return. |
| `page` | number | no | Page number to retrieve. |
| `sort` | object | no | Optional sort object with field and direction. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "pagination": {
        "nextPageToken": "string",
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Job offer records returned by Mona. |
| `pagination` | object | Pagination metadata for job offer results. |
| `pagination.nextPageToken` | string | Token for the next job offer page when available. |
| `pagination.total` | number | Total number of job offers available. |

## Native endpoint

Through the native Mona AI API, this operation is `POST /database/getJobOffersFromDatabase` (base URL `https://api.mona-ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-offers.md) for the provider-specific parameters and requirements.

