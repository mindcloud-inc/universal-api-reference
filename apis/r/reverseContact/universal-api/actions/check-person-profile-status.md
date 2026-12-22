# Reverse Contact: Check Person Profile Status



```
POST https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/check-person-profile-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reverse Contact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/check-person-profile-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/check-person-profile-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Public Social profile URL to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "exists": true,
      "experienceCount": 1,
      "lastUpdate": "2026-05-07T12:00:00.000Z",
      "schoolCount": 1,
      "skillCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `exists` | boolean |  |
| `experienceCount` | number |  |
| `lastUpdate` | date |  |
| `schoolCount` | number |  |
| `skillCount` | number |  |

## Native endpoint

Through the native Reverse Contact API, this operation is `POST /v2/fetch/persons/check` (base URL `https://api.reversecontact.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-person-profile-status.md) for the provider-specific parameters and requirements.

