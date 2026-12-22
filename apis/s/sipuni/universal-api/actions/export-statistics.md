# Sipuni: Export Statistics

Exports filtered call statistics from Sipuni.

```
POST https://connect.mindcloud.co/v2/universal/apps/sipuni/actions/export-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sipuni `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sipuni/actions/export-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "DD.MM.YYYY",
    "to": "DD.MM.YYYY"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sipuni/actions/export-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "DD.MM.YYYY",
      "to": "DD.MM.YYYY"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Start date in DD.MM.YYYY format. Example: `DD.MM.YYYY`. |
| `to` | string | yes | End date in DD.MM.YYYY format. Example: `DD.MM.YYYY`. |
| `type` | string | no | 0 all calls, 1 incoming, 2 outgoing, 3 internal. Default: `0`. |
| `state` | string | no | 0 all calls, 1 missed, 2 answered. Default: `0`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timeFrom` | string | no | Example: `HH:mm`. |
| `timeTo` | string | no | Example: `HH:mm`. |
| `tree` | string | no |  |
| `showTreeId` | string | no | Default: `0`. |
| `fromNumber` | string | no |  |
| `toNumber` | string | no |  |
| `numbersRinged` | string | no | Default: `0`. |
| `numbersInvolved` | string | no | Default: `0`. |
| `names` | string | no | Default: `0`. |
| `outgoingLine` | string | no | Default: `1`. |
| `toAnswer` | string | no |  |
| `anonymous` | string | no | Default: `1`. |
| `firstTime` | string | no | Default: `0`. |
| `dtmfUserAnswer` | string | no | Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Raw CSV response returned by Sipuni. |

## Native endpoint

Through the native Sipuni API, this operation is `GET /statistic/export` (base URL `https://sipuni.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-statistics.md) for the provider-specific parameters and requirements.

