# GrowthBook: Delete a single rampScheduleTemplate

Deletes an existing ramp schedule template from GrowthBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/delete-ramp-schedule-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrowthBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/delete-ramp-schedule-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "prj_19g6smo332up7"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/delete-ramp-schedule-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "prj_19g6smo332up7"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Default: `prj_19g6smo332up7`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deletedId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deletedId` | string |  |

## Native endpoint

Through the native GrowthBook API, this operation is `DELETE /ramp-schedule-templates/:id` (base URL `https://api.growthbook.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-ramp-schedule-template.md) for the provider-specific parameters and requirements.

