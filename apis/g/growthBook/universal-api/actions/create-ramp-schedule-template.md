# GrowthBook: Create a single rampScheduleTemplate

Creates a new ramp schedule template in GrowthBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/create-ramp-schedule-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrowthBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/create-ramp-schedule-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "sample",
    "steps[]": [
      "sample"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/create-ramp-schedule-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "sample",
      "steps[]": ["sample"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Default: `sample`. |
| `steps[]` | array<object> | yes | Default: `["sample"]`. |
| `endPatch` | object | no |  |
| `official` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rampScheduleTemplate": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rampScheduleTemplate` | object |  |

## Native endpoint

Through the native GrowthBook API, this operation is `POST /ramp-schedule-templates` (base URL `https://api.growthbook.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-ramp-schedule-template.md) for the provider-specific parameters and requirements.

