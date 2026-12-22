# Temp Stick: Update User Display Preferences

Updates Temp Stick display preferences for the current user.

```
POST https://connect.mindcloud.co/v2/universal/apps/tempStick/actions/update-user-display-preferences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Temp Stick `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tempStick/actions/update-user-display-preferences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "timezone": "America/New_York",
    "tempPref": "F"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tempStick/actions/update-user-display-preferences/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "timezone": "America/New_York",
      "tempPref": "F"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timezone` | string | yes | Time zone of the user, functionally used in determining if an alert should trigger if a time window is set Default: `America/New_York`. |
| `tempPref` | string | yes | Display alerts in fahrenheit or celsius Default: `F`. |
| `chartFill` | number | no | Set whether to have the chart normalized on the Y-axis Default: `1`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Temp Stick API returns.

## Native endpoint

Through the native Temp Stick API, this operation is `POST /user/display-preferences` (base URL `https://tempstickapi.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user-display-preferences.md) for the provider-specific parameters and requirements.

