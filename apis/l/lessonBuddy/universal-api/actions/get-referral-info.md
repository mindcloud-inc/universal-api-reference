# LessonBuddy: Get Referral Info

Retrieves referral bonus information for a family in LessonBuddy.

```
POST https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-referral-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LessonBuddy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-referral-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "familyId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-referral-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "familyId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `familyId` | number | yes | LessonBuddy family ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "family": {},
      "locationReferral": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `family` | object |  |
| `locationReferral` | object |  |

## Native endpoint

Through the native LessonBuddy API, this operation is `GET /v2/family/families/referral-info/:familyId` (base URL `https://api.lessonbuddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-referral-info.md) for the provider-specific parameters and requirements.

