# FullSession: List Website Sessions

Retrieves website visitor sessions from FullSession.

```
POST https://connect.mindcloud.co/v2/universal/apps/fullSession/actions/list-website-sessions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FullSession `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fullSession/actions/list-website-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string",
    "siteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fullSession/actions/list-website-sessions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string",
      "siteId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | Unique customer ID from Fullsession Setup. |
| `siteId` | string | yes | Unique site ID for the selected domain. |
| `startAfter` | number | no | Optional session timestamp in milliseconds. When provided, use the returned startAfter value to continue pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeTime": 1,
      "browser": "string",
      "browserFullVersion": "string",
      "city": "string",
      "country": "string",
      "countryCode": "string",
      "device": "string",
      "duration": 1,
      "endTime": 1,
      "exitPage": "string",
      "landingPage": "string",
      "os": "string",
      "pages": [
        {
          "fullPath": "string"
        }
      ],
      "referrer": "string",
      "startTime": 1,
      "userId": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeTime` | number |  |
| `browser` | string |  |
| `browserFullVersion` | string |  |
| `city` | string |  |
| `country` | string |  |
| `countryCode` | string |  |
| `device` | string |  |
| `duration` | number |  |
| `endTime` | number |  |
| `exitPage` | string |  |
| `landingPage` | string |  |
| `os` | string |  |
| `pages[].fullPath` | string |  |
| `referrer` | string |  |
| `startTime` | number |  |
| `userId` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native FullSession API, this operation is `GET /sessions/:customerId/:siteId` (base URL `https://app.fullsession.io/v1/external`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-website-sessions.md) for the provider-specific parameters and requirements.

