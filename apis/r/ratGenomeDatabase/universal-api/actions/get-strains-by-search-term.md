# Rat Genome Database: Get Strains By Search Term



```
POST https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-strains-by-search-term/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rat Genome Database `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-strains-by-search-term/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-strains-by-search-term/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "term": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `term` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "diseaseOrPhenotypeTerm": "string",
      "evidence": "string",
      "qualifier": "string",
      "refRgdId": "string",
      "strain": "string",
      "strainRgdId": 1,
      "strainType": "string",
      "withConditionsTerm": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `diseaseOrPhenotypeTerm` | string | Matched disease or phenotype term. |
| `evidence` | string | Evidence code. |
| `qualifier` | string | Qualifier for the disease or phenotype association. |
| `refRgdId` | string | Reference RGD identifier. |
| `strain` | string | Strain symbol or display label. |
| `strainRgdId` | number | RGD identifier for the strain. |
| `strainType` | string | Strain type label. |
| `withConditionsTerm` | string | Associated condition term when available. |

## Native endpoint

Through the native Rat Genome Database API, this operation is `GET /strains/search/:term` (base URL `https://rest.rgd.mcw.edu/rgdws`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-strains-by-search-term.md) for the provider-specific parameters and requirements.

