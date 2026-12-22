# GoodDay.work: List User Hourly Rate History

Retrieves hourly rate history from GoodDay.work for a user.

```
POST https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/list-user-hourly-rate-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoodDay.work `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/list-user-hourly-rate-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/list-user-hourly-rate-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | GoodDay user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fromDate": "string",
      "hourlyRate": 1,
      "toDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fromDate` | string | Effective-from date. |
| `hourlyRate` | number | Hourly rate value. |
| `toDate` | string | Effective-to date. |

## Native endpoint

Through the native GoodDay.work API, this operation is `GET /user/:userId/hourly-rate-history` (base URL `https://api.goodday.work/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-hourly-rate-history.md) for the provider-specific parameters and requirements.

