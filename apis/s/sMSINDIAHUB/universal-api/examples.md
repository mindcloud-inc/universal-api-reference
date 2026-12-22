# SMSINDIAHUB Universal API Examples

These examples use the MindCloud API key and SMSINDIAHUB connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Balance

Retrieves your SMS credit balance from SMSINDIAHUB.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/check-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/check-balance/run', {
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
      "rawResponse": "string"
    }
  ],
  "meta": {}
}
```

See the full [Check Balance action reference](actions/check-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sMSINDIAHUB/latest/actions/check-balance).

## Schedule Promotional SMS

Schedules a promotional SMS message in SMSINDIAHUB.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/schedule-promotional-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "msisdn": "string",
    "sid": "string",
    "msg": "string",
    "schedtime": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/schedule-promotional-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "msisdn": "string",
      "sid": "string",
      "msg": "string",
      "schedtime": "string"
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
      "ErrorCode": "string",
      "ErrorMessage": "string",
      "JobId": "string",
      "MessageData": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Schedule Promotional SMS action reference](actions/schedule-promotional-sms.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sMSINDIAHUB/latest/actions/schedule-promotional-sms).
