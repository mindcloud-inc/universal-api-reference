# Ice and Fire (Game of Thrones): List Houses



```
POST https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/list-houses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ice and Fire (Game of Thrones) `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/list-houses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/list-houses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no | Return only houses with this exact name. |
| `region` | string | no | Return only houses from this region. |
| `words` | string | no | Return only houses with these words. |
| `hasWords` | boolean | no | Return only houses that do or do not have words. |
| `hasTitles` | boolean | no | Return only houses that do or do not have titles. |
| `hasSeats` | boolean | no | Return only houses that do or do not have seats. |
| `hasDiedOut` | boolean | no | Return only houses that have or have not died out. |
| `hasAncestralWeapons` | boolean | no | Return only houses that do or do not have ancestral weapons. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ancestralWeapons": [
        "string"
      ],
      "cadetBranches": [
        "string"
      ],
      "coatOfArms": "string",
      "currentLord": "string",
      "diedOut": "string",
      "founded": "string",
      "founder": "string",
      "heir": "string",
      "name": "Ava Chen",
      "overlord": "string",
      "region": "string",
      "seats": [
        "string"
      ],
      "swornMembers": [
        "string"
      ],
      "titles": [
        "string"
      ],
      "url": "https://example.com",
      "words": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ancestralWeapons` | array<string> |  |
| `cadetBranches` | array<string> |  |
| `coatOfArms` | string |  |
| `currentLord` | string |  |
| `diedOut` | string |  |
| `founded` | string |  |
| `founder` | string |  |
| `heir` | string |  |
| `name` | string |  |
| `overlord` | string |  |
| `region` | string |  |
| `seats` | array<string> |  |
| `swornMembers` | array<string> |  |
| `titles` | array<string> |  |
| `url` | string |  |
| `words` | string |  |

## Native endpoint

Through the native Ice and Fire (Game of Thrones) API, this operation is `GET /houses` (base URL `https://anapioficeandfire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-houses.md) for the provider-specific parameters and requirements.

