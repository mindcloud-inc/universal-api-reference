# GenderAPI.io: Get Gender by Username (GET)

Retrieves gender details from GenderAPI.io by username.

```
POST https://connect.mindcloud.co/v2/universal/apps/genderAPIio/actions/get-gender-by-username-get/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GenderAPI.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/genderAPIio/actions/get-gender-by-username-get/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/genderAPIio/actions/get-gender-by-username-get/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes |  |
| `country` | string | no |  |
| `askToAI` | boolean | no |  |
| `forceToGenderize` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "duration": "string",
      "expires": 1,
      "gender": "string",
      "name": "Ava Chen",
      "probability": 1,
      "q": "string",
      "remaining_credits": 1,
      "status": true,
      "total_names": 1,
      "used_credits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string | The most likely country code. |
| `duration` | string | Processing time for the request. |
| `expires` | number | Unix timestamp for plan expiration. |
| `gender` | string | Predicted gender result. |
| `name` | string | The extracted or normalized first name. |
| `probability` | number | Confidence percentage for the prediction. |
| `q` | string | The submitted query value. |
| `remaining_credits` | number | The number of credits remaining after the request. |
| `status` | boolean | Whether the request was successful. |
| `total_names` | number | The number of samples behind the prediction. |
| `used_credits` | number | The number of credits used for the request. |

## Native endpoint

Through the native GenderAPI.io API, this operation is `GET /api/username` (base URL `https://api.genderapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-gender-by-username-get.md) for the provider-specific parameters and requirements.

