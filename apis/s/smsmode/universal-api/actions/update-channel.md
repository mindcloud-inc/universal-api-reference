# smsmode: Update Channel



```
POST https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/update-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smsmode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/update-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organisationId": "string",
    "channelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/update-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organisationId": "string",
      "channelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organisationId` | string | yes | Organisation ID path parameter from the smsmode API route. |
| `channelId` | string | yes | Channel ID path parameter from the smsmode API route. |
| `name` | string | no | Name request body field documented by the smsmode API. |
| `dailyConsumptionLimit` | number | no | Daily Consumption Limit request body field documented by the smsmode API. |
| `defaultCallbackUrlStatus` | string | no | Default Status Callback URL request body field documented by the smsmode API. |
| `defaultCallbackUrlMo` | string | no | Default MO Callback URL request body field documented by the smsmode API. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dailyConsumptionLimit": 1,
      "defaultCallbackUrlMo": "https://example.com",
      "defaultCallbackUrlStatus": "https://example.com",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dailyConsumptionLimit` | number |  |
| `defaultCallbackUrlMo` | string |  |
| `defaultCallbackUrlStatus` | string |  |
| `name` | string |  |

## Native endpoint

Through the native smsmode API, this operation is `PATCH commons/v1/organisations/:organisationId/channels/:channelId` (base URL `https://rest.smsmode.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-channel.md) for the provider-specific parameters and requirements.

