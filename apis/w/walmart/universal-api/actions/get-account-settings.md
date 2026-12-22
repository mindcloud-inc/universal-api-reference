# Walmart: Get Account Settings

https://developer.walmart.com/us-marketplace/reference/getaccountlevelsettings

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-account-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-account-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-account-settings/run', {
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
      "calendarDayConfiguration": {
        "additionalDaysOff": [
          "string"
        ],
        "carrierWeekendCalendar": {
          "saturday": {
            "workingDay": true
          },
          "sunday": {
            "workingDay": true
          }
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calendarDayConfiguration.additionalDaysOff[]` | string |  |
| `calendarDayConfiguration.carrierWeekendCalendar.saturday.workingDay` | boolean |  |
| `calendarDayConfiguration.carrierWeekendCalendar.sunday.workingDay` | boolean |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/settings/shipping/account` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-settings.md) for the provider-specific parameters and requirements.

