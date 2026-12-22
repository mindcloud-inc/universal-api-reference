# Podscan: Get Podcast Demographics

Retrieves podcast demographics data from Podscan.

```
POST https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-podcast-demographics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podscan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-podcast-demographics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "podcast": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-podcast-demographics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "podcast": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `podcast` | string | yes | The podcast ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "age": "string",
      "age_distribution": [
        {}
      ],
      "age_gender_distribution": [
        {}
      ],
      "brand_relationship": {},
      "content_habits": {},
      "education_level": "string",
      "engagement_level": "string",
      "episodes_analyzed": 1,
      "family_status_distribution": [
        {}
      ],
      "gender_skew": "string",
      "geographic_distribution": [
        {}
      ],
      "ideological_leaning": {},
      "living_environment": {},
      "professional_industry": [
        {}
      ],
      "purchasing_power": "string",
      "technology_adoption": {},
      "total_episodes": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `age` | string |  |
| `age_distribution` | array<object> |  |
| `age_gender_distribution` | array<object> |  |
| `brand_relationship` | object |  |
| `content_habits` | object |  |
| `education_level` | string |  |
| `engagement_level` | string |  |
| `episodes_analyzed` | number |  |
| `family_status_distribution` | array<object> |  |
| `gender_skew` | string |  |
| `geographic_distribution` | array<object> |  |
| `ideological_leaning` | object |  |
| `living_environment` | object |  |
| `professional_industry` | array<object> |  |
| `purchasing_power` | string |  |
| `technology_adoption` | object |  |
| `total_episodes` | number |  |

## Native endpoint

Through the native Podscan API, this operation is `GET /podcasts/{podcast}/demographics` (base URL `https://podscan.fm/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-podcast-demographics.md) for the provider-specific parameters and requirements.

