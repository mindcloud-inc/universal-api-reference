# Ice and Fire (Game of Thrones): Get House



```
POST https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-house/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ice and Fire (Game of Thrones) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-house/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "houseId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-house/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "houseId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `houseId` | number | yes | The numeric ID of the house to retrieve. |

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

Through the native Ice and Fire (Game of Thrones) API, this operation is `GET /houses/:houseId` (base URL `https://anapioficeandfire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-house.md) for the provider-specific parameters and requirements.

