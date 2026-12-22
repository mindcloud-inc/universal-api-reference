# smsmode: Get Consumption



```
POST https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-consumption/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smsmode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-consumption/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "consumptionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-consumption/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "consumptionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | Channel ID path parameter from the smsmode API route. |
| `consumptionId` | string | yes | Consumption ID path parameter from the smsmode API route. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": {
        "channelId": "string",
        "flow": "string",
        "name": "Ava Chen",
        "type": "string"
      },
      "consumptionId": "string",
      "href": "string",
      "items": [
        {
          "lookup": {
            "country": "string",
            "countryPrefix": "string",
            "isoCountryCode": "string",
            "mcc": "string",
            "mccMnc": "string",
            "mnc": "string",
            "network": "string"
          },
          "price": {
            "amount": 1,
            "currency": "string"
          },
          "quantity": 1,
          "statuses": [
            {
              "quantity": 1,
              "value": "string"
            }
          ]
        }
      ],
      "price": {
        "amount": 1,
        "currency": "string"
      },
      "quantity": 1,
      "startDate": "2026-05-07T12:00:00.000Z",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel.channelId` | string |  |
| `channel.flow` | string |  |
| `channel.name` | string |  |
| `channel.type` | string |  |
| `consumptionId` | string |  |
| `href` | string |  |
| `items[].lookup.country` | string |  |
| `items[].lookup.countryPrefix` | string |  |
| `items[].lookup.isoCountryCode` | string |  |
| `items[].lookup.mcc` | string |  |
| `items[].lookup.mccMnc` | string |  |
| `items[].lookup.mnc` | string |  |
| `items[].lookup.network` | string |  |
| `items[].price.amount` | number |  |
| `items[].price.currency` | string |  |
| `items[].quantity` | number |  |
| `items[].statuses[].quantity` | number |  |
| `items[].statuses[].value` | string |  |
| `price.amount` | number |  |
| `price.currency` | string |  |
| `quantity` | number |  |
| `startDate` | date |  |
| `type` | string |  |

## Native endpoint

Through the native smsmode API, this operation is `GET commons/v1/channels/:channelId/consumptions/:consumptionId` (base URL `https://rest.smsmode.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-consumption.md) for the provider-specific parameters and requirements.

