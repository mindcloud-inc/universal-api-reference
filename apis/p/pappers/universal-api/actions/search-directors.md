# Pappers: Search Directors



```
POST https://connect.mindcloud.co/v2/universal/apps/pappers/actions/search-directors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pappers `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pappers/actions/search-directors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pappers/actions/search-directors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Search term |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actuel": true,
      "datePremierePriseDePoste": "string",
      "datePriseDePoste": "string",
      "denomination": "string",
      "email": "ava@example.com",
      "entreprises": [
        {}
      ],
      "formeJuridique": "string",
      "nbEntreprisesTotal": 1,
      "nomComplet": "string",
      "personneMorale": true,
      "precedentsPostes": [
        {}
      ],
      "qualite": "string",
      "qualites": [
        "string"
      ],
      "siren": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actuel` | boolean |  |
| `datePremierePriseDePoste` | string |  |
| `datePriseDePoste` | string |  |
| `denomination` | string |  |
| `email` | string |  |
| `entreprises` | array<object> |  |
| `formeJuridique` | string |  |
| `nbEntreprisesTotal` | number |  |
| `nomComplet` | string |  |
| `personneMorale` | boolean |  |
| `precedentsPostes` | array<object> |  |
| `qualite` | string |  |
| `qualites` | array<string> |  |
| `siren` | string |  |

## Native endpoint

Through the native Pappers API, this operation is `GET /recherche-dirigeants` (base URL `https://api.pappers.fr/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-directors.md) for the provider-specific parameters and requirements.

