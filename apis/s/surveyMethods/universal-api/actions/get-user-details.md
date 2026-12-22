# SurveyMethods: Get User Details



```
POST https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/get-user-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SurveyMethods `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/get-user-details/run', {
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
      "rowcount": 1,
      "status": "string",
      "user": {
        "account_type": "string",
        "expires_on": "2026-05-07T12:00:00.000Z",
        "license": {
          "license_expires_on": "2026-05-07T12:00:00.000Z",
          "total_licenses": 1,
          "used_licenses": 1
        },
        "member_since": "2026-05-07T12:00:00.000Z",
        "subscription_status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rowcount` | number |  |
| `status` | string |  |
| `user` | object |  |
| `user.account_type` | string |  |
| `user.expires_on` | date |  |
| `user.license` | object |  |
| `user.license.license_expires_on` | date |  |
| `user.license.total_licenses` | number |  |
| `user.license.used_licenses` | number |  |
| `user.member_since` | date |  |
| `user.subscription_status` | string |  |

## Native endpoint

Through the native SurveyMethods API, this operation is `GET /:loginId/:apiKey/users/details/` (base URL `https://api.surveymethods.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-details.md) for the provider-specific parameters and requirements.

