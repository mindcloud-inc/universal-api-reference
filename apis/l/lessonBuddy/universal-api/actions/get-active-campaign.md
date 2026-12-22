# LessonBuddy: Get Active Campaign

Retrieves the active campaign for a location in LessonBuddy.

```
POST https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-active-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LessonBuddy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-active-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-active-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationId` | number | yes | LessonBuddy location ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignPhase": {},
      "endDate": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen",
      "startDate": "2026-05-07T12:00:00.000Z",
      "template": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignPhase` | object |  |
| `endDate` | date |  |
| `id` | number |  |
| `name` | string |  |
| `startDate` | date |  |
| `template` | object |  |

## Native endpoint

Through the native LessonBuddy API, this operation is `GET /v2/campaign/campaigns/location/:locationId/active` (base URL `https://api.lessonbuddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-active-campaign.md) for the provider-specific parameters and requirements.

