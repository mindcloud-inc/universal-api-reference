# TeleSign Universal API Examples

These examples use the MindCloud API key and TeleSign connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Phone Number Channel Capability



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/check-phone-number-channel-capability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channel": "string",
    "phoneNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/check-phone-number-channel-capability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channel": "string",
      "phoneNumber": "string"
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
      "reference_id": "string",
      "status": {
        "code": 1,
        "description": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Check Phone Number Channel Capability action reference](actions/check-phone-number-channel-capability.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/teleSign/latest/actions/check-phone-number-channel-capability).

## Create Masked SMS Session



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/create-masked-sms-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/create-masked-sms-session/run', {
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
      "external_id": "string",
      "reference_id": "string",
      "session_data": {
        "phone_number_1": {
          "masked_id": "string"
        },
        "phone_number_2": {
          "masked_id": "string"
        },
        "resource": "string",
        "session_end_on": "string",
        "validity": "string"
      },
      "status": {
        "code": 1,
        "description": "string",
        "updated_on": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Create Masked SMS Session action reference](actions/create-masked-sms-session.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/teleSign/latest/actions/create-masked-sms-session).
