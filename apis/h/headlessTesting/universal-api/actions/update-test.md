# Headless Testing: Update Test

Updates a test in Headless Testing.

```
POST https://connect.mindcloud.co/v2/universal/apps/headlessTesting/actions/update-test/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Headless Testing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/headlessTesting/actions/update-test/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webdriver_session_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/headlessTesting/actions/update-test/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webdriver_session_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webdriver_session_id` | string | yes | WebDriver session identifier from the path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "browser": "string",
      "build": "string",
      "id": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browser` | string |  |
| `build` | string |  |
| `id` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Headless Testing API, this operation is `PUT /tests/:webdriver_session_id` (base URL `https://api.testingbot.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-test.md) for the provider-specific parameters and requirements.

