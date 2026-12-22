# Time Doctor: Get Authorization

Retrieves authorization details from Time Doctor.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/get-authorization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Time Doctor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/get-authorization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/get-authorization/run', {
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
      "active": true,
      "adminSettings": {},
      "companies": [
        {}
      ],
      "email": "ava@example.com",
      "emailConfirmed": true,
      "id": "string",
      "lastSeenGlobal": {},
      "lastTrackGlobal": {},
      "name": "Ava Chen",
      "timezones": "string",
      "twoFactorAuth": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `adminSettings` | object |  |
| `companies` | array<object> |  |
| `email` | string |  |
| `emailConfirmed` | boolean |  |
| `id` | string |  |
| `lastSeenGlobal` | object |  |
| `lastTrackGlobal` | object |  |
| `name` | string |  |
| `timezones` | string |  |
| `twoFactorAuth` | boolean |  |

## Native endpoint

Through the native Time Doctor API, this operation is `GET /api/1.0/authorization` (base URL `https://api2.timedoctor.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-authorization.md) for the provider-specific parameters and requirements.

