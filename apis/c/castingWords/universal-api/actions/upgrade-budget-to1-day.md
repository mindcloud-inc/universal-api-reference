# CastingWords: Upgrade Budget To 1-Day

Updates a budget CastingWords order to 1-day service.

```
POST https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/upgrade-budget-to1-day/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CastingWords `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/upgrade-budget-to1-day/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "audiofile_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/upgrade-budget-to1-day/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "audiofile_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `audiofile_id` | string | yes | CastingWords audiofile ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `test` | string | no | Set to 1 to run a CastingWords test upgrade. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | CastingWords result message. |

## Native endpoint

Through the native CastingWords API, this operation is `POST audiofile/:audiofile_id/upgrade` (base URL `https://castingwords.com/store/API4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upgrade-budget-to1-day.md) for the provider-specific parameters and requirements.

