# People Data Labs: Clean School



```
POST https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/clean-school/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a People Data Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/clean-school/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/clean-school/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | School name to standardize into canonical school data. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "facebookUrl": "https://example.com",
      "id": "string",
      "linkedinId": "https://example.com",
      "linkedinUrl": "https://example.com",
      "location": {
        "continent": "string",
        "country": "string",
        "locality": "string",
        "name": "Ava Chen",
        "region": "string"
      },
      "matchedOn": [
        [
          "string"
        ]
      ],
      "name": "Ava Chen",
      "status": 1,
      "twitterUrl": "https://example.com",
      "type": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `facebookUrl` | string |  |
| `id` | string |  |
| `linkedinId` | string |  |
| `linkedinUrl` | string |  |
| `location.continent` | string |  |
| `location.country` | string |  |
| `location.locality` | string |  |
| `location.name` | string |  |
| `location.region` | string |  |
| `matchedOn[]` | array<string> |  |
| `name` | string |  |
| `status` | number |  |
| `twitterUrl` | string |  |
| `type` | string |  |
| `website` | string |  |

## Native endpoint

Through the native People Data Labs API, this operation is `GET /school/clean` (base URL `https://api.peopledatalabs.com/v5`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/clean-school.md) for the provider-specific parameters and requirements.

