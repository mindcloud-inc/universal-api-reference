# Harry Potter: List Characters By House

Retrieves Harry Potter characters by Hogwarts house.

```
POST https://connect.mindcloud.co/v2/universal/apps/harryPotter/actions/list-characters-by-house/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harry Potter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harryPotter/actions/list-characters-by-house/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "house": "Select a house"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harryPotter/actions/list-characters-by-house/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "house": "Select a house"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `house` | string | yes | Hogwarts house to filter by. One of: `0`, `1`, `2`, `3`. Example: `Select a house`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actor": "string",
      "alive": true,
      "alternate_actors": [
        "string"
      ],
      "alternate_names": [
        "Ava Chen"
      ],
      "ancestry": "string",
      "dateOfBirth": "string",
      "eyeColour": "string",
      "gender": "string",
      "hairColour": "string",
      "hogwartsStaff": true,
      "hogwartsStudent": true,
      "house": "string",
      "id": "string",
      "image": "string",
      "name": "Ava Chen",
      "patronus": "string",
      "species": "string",
      "wand": {},
      "wizard": true,
      "yearOfBirth": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actor` | string |  |
| `alive` | boolean |  |
| `alternate_actors` | array<string> |  |
| `alternate_names` | array<string> |  |
| `ancestry` | string |  |
| `dateOfBirth` | string |  |
| `eyeColour` | string |  |
| `gender` | string |  |
| `hairColour` | string |  |
| `hogwartsStaff` | boolean |  |
| `hogwartsStudent` | boolean |  |
| `house` | string |  |
| `id` | string |  |
| `image` | string |  |
| `name` | string |  |
| `patronus` | string |  |
| `species` | string |  |
| `wand` | object |  |
| `wizard` | boolean |  |
| `yearOfBirth` | number |  |

## Native endpoint

Through the native Harry Potter API, this operation is `GET /api/characters/house/:house` (base URL `https://hp-api.onrender.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-characters-by-house.md) for the provider-specific parameters and requirements.

