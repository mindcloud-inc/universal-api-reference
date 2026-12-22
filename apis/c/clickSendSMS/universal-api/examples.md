# ClickSend SMS Universal API Examples

These examples use the MindCloud API key and ClickSend SMS connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Calculate SMS Campaign Price

Calculates SMS campaign pricing in ClickSend SMS.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickSendSMS/actions/calculate-sms-campaign-price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickSendSMS/actions/calculate-sms-campaign-price/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "blockedCount": 1,
      "currency": {
        "currencyNameLong": "Ava Chen",
        "currencyNameShort": "Ava Chen",
        "currencyPrefixC": "string",
        "currencyPrefixD": "string",
        "maxRechargeAmount": "string",
        "minRechargeAmount": "string"
      },
      "data": {
        "body": {},
        "from": {},
        "schedule": 1
      },
      "totalCount": 1,
      "totalPrice": "string"
    }
  ],
  "meta": {}
}
```

See the full [Calculate SMS Campaign Price action reference](actions/calculate-sms-campaign-price.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clickSendSMS/latest/actions/calculate-sms-campaign-price).

## Cancel SMS

Cancels an SMS message in ClickSend SMS.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickSendSMS/actions/cancel-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "message_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickSendSMS/actions/cancel-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "message_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "httpCode": "string",
      "responseCode": "string",
      "responseMsg": "string"
    }
  ],
  "meta": {}
}
```

See the full [Cancel SMS action reference](actions/cancel-sms.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clickSendSMS/latest/actions/cancel-sms).
