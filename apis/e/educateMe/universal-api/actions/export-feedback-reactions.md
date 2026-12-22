# EducateMe: Export Feedback Reactions

Exports feedback reactions from EducateMe.

```
POST https://connect.mindcloud.co/v2/universal/apps/educateMe/actions/export-feedback-reactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EducateMe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/educateMe/actions/export-feedback-reactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/educateMe/actions/export-feedback-reactions/run', {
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
| `periodStart` | string | no |  |
| `periodEnd` | string | no |  |
| `courseIds` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "reaction0": 1,
      "reaction1": 1,
      "reaction2": 1,
      "reaction3": 1,
      "reaction4": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `reaction0` | number |  |
| `reaction1` | number |  |
| `reaction2` | number |  |
| `reaction3` | number |  |
| `reaction4` | number |  |

## Native endpoint

Through the native EducateMe API, this operation is `GET /courses/feedback_reactions` (base URL `https://api.educate-me.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-feedback-reactions.md) for the provider-specific parameters and requirements.

