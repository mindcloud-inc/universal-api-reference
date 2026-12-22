# Rat Genome Database: Get Variants By Position



```
POST https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-variants-by-position/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rat Genome Database `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-variants-by-position/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chr": "string",
    "start": 1,
    "stop": 1,
    "mapKey": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-variants-by-position/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chr": "string",
      "start": 1,
      "stop": 1,
      "mapKey": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chr` | string | yes |  |
| `start` | number | yes |  |
| `stop` | number | yes |  |
| `mapKey` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chromosome": "string",
      "clinvarId": "string",
      "endPos": 1,
      "genicStatus": "string",
      "id": 1,
      "mapKey": 1,
      "paddingBase": "string",
      "referenceNucleotide": "string",
      "rsId": "string",
      "speciesTypeKey": 1,
      "startPos": 1,
      "variantNucleotide": "string",
      "variantType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chromosome` | string | Chromosome label. |
| `clinvarId` | string | ClinVar identifier when available. |
| `endPos` | number | Variant end position. |
| `genicStatus` | string | Genic status label. |
| `id` | number | Variant record identifier. |
| `mapKey` | number | Assembly map key. |
| `paddingBase` | string | Padding base for indels when available. |
| `referenceNucleotide` | string | Reference nucleotide sequence. |
| `rsId` | string | dbSNP rsID when available. |
| `speciesTypeKey` | number | Species type key. |
| `startPos` | number | Variant start position. |
| `variantNucleotide` | string | Alternate nucleotide sequence. |
| `variantType` | string | Variant type label. |

## Native endpoint

Through the native Rat Genome Database API, this operation is `GET /variants/:chr/:start/:stop/:mapKey` (base URL `https://rest.rgd.mcw.edu/rgdws`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-variants-by-position.md) for the provider-specific parameters and requirements.

