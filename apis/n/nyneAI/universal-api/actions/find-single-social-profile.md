# Nyne AI: Find Single Social Profile

Retrieves one social profile for a person from Nyne AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/find-single-social-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nyne AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/find-single-social-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/find-single-social-profile/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "created_on": "2026-05-07T12:00:00.000Z",
      "message": "string",
      "profile": {},
      "request_id": "string",
      "results": [
        {}
      ],
      "status": "string",
      "success": true,
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_on` | date | Job creation timestamp. |
| `message` | string | Provider status message. |
| `profile` | object | Matched social profile. |
| `request_id` | string | Nyne request identifier. |
| `results` | array<object> | Candidate profile matches. |
| `status` | string | Processing status. |
| `success` | boolean | Whether the lookup completed or was accepted. |
| `timestamp` | date | Response timestamp. |

## Native endpoint

Through the native Nyne AI API, this operation is `POST /person/single-social-lookup` (base URL `https://api.nyne.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-single-social-profile.md) for the provider-specific parameters and requirements.

