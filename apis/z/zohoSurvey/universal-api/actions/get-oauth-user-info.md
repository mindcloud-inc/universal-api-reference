# Zoho Survey: Get OAuth User Info

Retrieves connected Zoho account user info for Zoho Survey.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoSurvey/actions/get-oauth-user-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Survey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSurvey/actions/get-oauth-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoSurvey/actions/get-oauth-user-info/run', {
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
      "Display_Name": "Ava Chen",
      "Email": "ava@example.com",
      "First_Name": "Ava",
      "Last_Name": "Chen",
      "ZUID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Display_Name` | string | Zoho display name from the OAuth user info response. |
| `Email` | string | Zoho email address from the OAuth user info response. |
| `First_Name` | string | Zoho first name from the OAuth user info response. |
| `Last_Name` | string | Zoho last name from the OAuth user info response. |
| `ZUID` | number | Zoho user identifier from the OAuth user info response. |

## Native endpoint

Through the native Zoho Survey API, this operation is `GET {{credentials.authorizeRequest.["accounts-server"]}}/oauth/user/info` (base URL `https://survey.zoho.com/api/v1/external-private`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-oauth-user-info.md) for the provider-specific parameters and requirements.

