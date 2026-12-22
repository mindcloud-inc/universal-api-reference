# Transport for London: Plan Journey

Plans a journey between locations in Transport for London.

```
POST https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/plan-journey/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transport for London `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/plan-journey/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "to": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/plan-journey/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "to": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Journey origin: coordinates, postcode, Naptan ID, Stop ID, or free text. |
| `to` | string | yes | Journey destination: coordinates, postcode, Naptan ID, Stop ID, or free text. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mode` | string | no | Optional comma-separated journey modes, such as tube,bus,walking. |
| `date` | string | no | Optional journey date in yyyyMMdd format. |
| `time` | string | no | Optional journey time in HHmm format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "journeys": [
        {}
      ],
      "lines": [
        {}
      ],
      "recommendedMaxAgeMinutes": 1,
      "searchCriteria": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `journeys` | array<object> |  |
| `lines` | array<object> |  |
| `recommendedMaxAgeMinutes` | number |  |
| `searchCriteria` | object |  |

## Native endpoint

Through the native Transport for London API, this operation is `GET /Journey/JourneyResults/:from/to/:to` (base URL `https://api.tfl.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/plan-journey.md) for the provider-specific parameters and requirements.

