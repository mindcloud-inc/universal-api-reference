# PokéAPI: Get API Resources

Retrieves PokéAPI resource endpoints.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-api-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-api-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-api-resources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "ability": "string",
      "berry": "string",
      "berry-firmness": "string",
      "berry-flavor": "string",
      "characteristic": "string",
      "contest-effect": "string",
      "contest-type": "string",
      "egg-group": "string",
      "encounter-condition": "string",
      "encounter-condition-value": "string",
      "encounter-method": "string",
      "evolution-chain": "string",
      "evolution-trigger": "string",
      "gender": "string",
      "generation": "string",
      "growth-rate": "string",
      "item": "string",
      "item-attribute": "string",
      "item-category": "string",
      "item-fling-effect": "string",
      "item-pocket": "string",
      "language": "string",
      "location": "string",
      "location-area": "string",
      "machine": "string",
      "meta": "string",
      "move": "string",
      "move-ailment": "string",
      "move-battle-style": "string",
      "move-category": "string",
      "move-damage-class": "string",
      "move-learn-method": "string",
      "move-target": "string",
      "nature": "string",
      "pal-park-area": "string",
      "pokeathlon-stat": "string",
      "pokedex": "string",
      "pokemon": "string",
      "pokemon-color": "string",
      "pokemon-form": "string",
      "pokemon-habitat": "string",
      "pokemon-shape": "string",
      "pokemon-species": "string",
      "region": "string",
      "stat": "string",
      "super-contest-effect": "string",
      "type": "string",
      "version": "string",
      "version-group": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ability` | string |  |
| `berry` | string |  |
| `berry-firmness` | string |  |
| `berry-flavor` | string |  |
| `characteristic` | string |  |
| `contest-effect` | string |  |
| `contest-type` | string |  |
| `egg-group` | string |  |
| `encounter-condition` | string |  |
| `encounter-condition-value` | string |  |
| `encounter-method` | string |  |
| `evolution-chain` | string |  |
| `evolution-trigger` | string |  |
| `gender` | string |  |
| `generation` | string |  |
| `growth-rate` | string |  |
| `item` | string |  |
| `item-attribute` | string |  |
| `item-category` | string |  |
| `item-fling-effect` | string |  |
| `item-pocket` | string |  |
| `language` | string |  |
| `location` | string |  |
| `location-area` | string |  |
| `machine` | string |  |
| `meta` | string |  |
| `move` | string |  |
| `move-ailment` | string |  |
| `move-battle-style` | string |  |
| `move-category` | string |  |
| `move-damage-class` | string |  |
| `move-learn-method` | string |  |
| `move-target` | string |  |
| `nature` | string |  |
| `pal-park-area` | string |  |
| `pokeathlon-stat` | string |  |
| `pokedex` | string |  |
| `pokemon` | string |  |
| `pokemon-color` | string |  |
| `pokemon-form` | string |  |
| `pokemon-habitat` | string |  |
| `pokemon-shape` | string |  |
| `pokemon-species` | string |  |
| `region` | string |  |
| `stat` | string |  |
| `super-contest-effect` | string |  |
| `type` | string |  |
| `version` | string |  |
| `version-group` | string |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET /` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-resources.md) for the provider-specific parameters and requirements.

