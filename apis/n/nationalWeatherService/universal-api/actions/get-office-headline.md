# National Weather Service: Get Office Headline

Retrieves an office headline from National Weather Service.

```
POST https://connect.mindcloud.co/v2/universal/apps/nationalWeatherService/actions/get-office-headline/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a National Weather Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalWeatherService/actions/get-office-headline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nationalWeatherService/actions/get-office-headline/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `headlineId` | string | no | NWS office headline identifier. |
| `officeId` | string | no | NWS forecast office identifier, such as BOU. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native National Weather Service API returns.

## Native endpoint

Through the native National Weather Service API, this operation is `GET /offices/:officeId/headlines/:headlineId` (base URL `https://api.weather.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-office-headline.md) for the provider-specific parameters and requirements.

