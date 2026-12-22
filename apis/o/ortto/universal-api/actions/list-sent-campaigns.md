# Ortto: List Sent Campaigns



```
POST https://connect.mindcloud.co/v2/universal/apps/ortto/actions/list-sent-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ortto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ortto/actions/list-sent-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "start": {},
    "end": {},
    "timezone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ortto/actions/list-sent-campaigns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "start": {},
      "end": {},
      "timezone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | object | yes | Calendar window start with year and month keys. |
| `end` | object | yes | Calendar window end with year and month keys. |
| `timezone` | string | yes | IANA timezone used for the calendar window. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {
        "totalActiveCampaigns": 1,
        "totalCampaigns": 1
      },
      "today": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta.totalActiveCampaigns` | number |  |
| `meta.totalCampaigns` | number |  |
| `today` | string |  |

## Native endpoint

Through the native Ortto API, this operation is `POST /campaign/calendar` (base URL `{{credentials.apiBaseUrl}}/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sent-campaigns.md) for the provider-specific parameters and requirements.

