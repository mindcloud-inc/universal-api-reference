# Time Doctor: Get User Totals

Retrieves user totals from Time Doctor.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/get-user-totals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Time Doctor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/get-user-totals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/get-user-totals/run', {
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
      "adminsCount": 1,
      "managersCount": 1,
      "regularUsersCount": 1,
      "totalUsers": 1,
      "usersWithBlurScreenshotsEnabled": 1,
      "usersWithEditTimeEnabled": 1,
      "usersWithScreenshotsEnabled": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adminsCount` | number |  |
| `managersCount` | number |  |
| `regularUsersCount` | number |  |
| `totalUsers` | number |  |
| `usersWithBlurScreenshotsEnabled` | number |  |
| `usersWithEditTimeEnabled` | number |  |
| `usersWithScreenshotsEnabled` | number |  |

## Native endpoint

Through the native Time Doctor API, this operation is `GET /api/1.0/users/totals` (base URL `https://api2.timedoctor.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-totals.md) for the provider-specific parameters and requirements.

