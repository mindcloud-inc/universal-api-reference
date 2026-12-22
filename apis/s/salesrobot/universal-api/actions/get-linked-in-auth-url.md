# Salesrobot: Get LinkedIn Auth URL



```
POST https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/get-linked-in-auth-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesrobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/get-linked-in-auth-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailId": "ava@example.com",
    "timeZone": "America/New_York"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/get-linked-in-auth-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailId": "ava@example.com",
      "timeZone": "America/New_York"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailId` | string | yes | LinkedIn email address to onboard |
| `billAccount` | boolean | no | Whether to bill the connected LinkedIn account Default: `true`. |
| `editAccount` | boolean | no | Whether this is an existing account edit flow Default: `false`. |
| `timeZone` | string | yes | IANA time zone for the account Default: `America/New_York`. |
| `domain` | string | no | Origin domain for the onboarding flow Default: `app.salesrobot.co`. |
| `path` | string | no | Origin path for the onboarding flow Default: `/`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Salesrobot API returns.

## Native endpoint

Through the native Salesrobot API, this operation is `POST /api/linkedin/account/auth` (base URL `https://api.boomtechinc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-linked-in-auth-url.md) for the provider-specific parameters and requirements.

