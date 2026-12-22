# WaniKani: Get Review Statistic

Retrieves a review statistic from WaniKani.

```
POST https://connect.mindcloud.co/v2/universal/apps/waniKani/actions/get-review-statistic/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaniKani `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waniKani/actions/get-review-statistic/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waniKani/actions/get-review-statistic/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Unique identifier of the review statistic. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "hidden": true,
      "meaningCorrect": 1,
      "meaningCurrentStreak": 1,
      "meaningIncorrect": 1,
      "meaningMaxStreak": 1,
      "percentageCorrect": 1,
      "readingCorrect": 1,
      "readingCurrentStreak": 1,
      "readingIncorrect": 1,
      "readingMaxStreak": 1,
      "subjectId": 1,
      "subjectType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `hidden` | boolean |  |
| `meaningCorrect` | number |  |
| `meaningCurrentStreak` | number |  |
| `meaningIncorrect` | number |  |
| `meaningMaxStreak` | number |  |
| `percentageCorrect` | number |  |
| `readingCorrect` | number |  |
| `readingCurrentStreak` | number |  |
| `readingIncorrect` | number |  |
| `readingMaxStreak` | number |  |
| `subjectId` | number |  |
| `subjectType` | string |  |

## Native endpoint

Through the native WaniKani API, this operation is `GET /review_statistics/[:id]` (base URL `https://api.wanikani.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-review-statistic.md) for the provider-specific parameters and requirements.

