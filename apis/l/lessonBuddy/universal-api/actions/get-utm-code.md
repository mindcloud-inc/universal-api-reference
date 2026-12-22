# LessonBuddy: Get UTM Code

Finds a UTM code in LessonBuddy by tracking parameters.

```
POST https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-utm-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LessonBuddy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-utm-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "utmSource": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-utm-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "utmSource": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `utmSource` | string | yes | Specific traffic source, such as direct, google, facebook, or newsletter. |
| `utmMedium` | string | no | General traffic medium, such as social, email, or website. |
| `utmCampaign` | string | no | Campaign name, such as npo_promo or fall_sale. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `utmTerm` | string | no | Optional paid-search term or keyword. |
| `utmContent` | string | no | Optional content identifier used to distinguish campaign variants. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign": "string",
      "content": "string",
      "id": 1,
      "medium": "string",
      "source": "string",
      "term": "string",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign` | string |  |
| `content` | string |  |
| `id` | number |  |
| `medium` | string |  |
| `source` | string |  |
| `term` | string |  |
| `uid` | string |  |

## Native endpoint

Through the native LessonBuddy API, this operation is `GET /v2/campaign/utm-codes` (base URL `https://api.lessonbuddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-utm-code.md) for the provider-specific parameters and requirements.

