# ThriveDesk: Get Account



```
POST https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThriveDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/get-account/run', {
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
      "company": {},
      "had_onboarding_survey": true,
      "inboxes": [
        "string"
      ],
      "onboarding": {},
      "organizations": [
        {}
      ],
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | object | Company/account details. |
| `had_onboarding_survey` | boolean | Whether onboarding survey was completed. |
| `inboxes` | array<string> | Inbox IDs available to the current user. |
| `onboarding` | object | Onboarding completion flags. |
| `organizations` | array<object> | Organizations available to the current user. |
| `user` | object | Current user details. |

## Native endpoint

Through the native ThriveDesk API, this operation is `GET /v1/me` (base URL `https://api.thrivedesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

