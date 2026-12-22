# Rat Genome Database: Get Annotations For Term



```
POST https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-annotations-for-term/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rat Genome Database `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-annotations-for-term/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accId": "string",
    "speciesTypeKey": 1,
    "includeChildren": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-annotations-for-term/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accId": "string",
      "speciesTypeKey": 1,
      "includeChildren": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accId` | string | yes |  |
| `speciesTypeKey` | number | yes |  |
| `includeChildren` | boolean | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alteration": "string",
      "alterationLocation": "string",
      "annotatedObjectRgdId": 1,
      "annotationExtension": "string",
      "aspect": "string",
      "associatedWith": "string",
      "createdBy": 1,
      "createdDate": "2026-05-07T12:00:00.000Z",
      "dataSrc": "string",
      "evidence": "string",
      "geneProductFormId": "string",
      "key": 1,
      "lastModifiedBy": 1,
      "lastModifiedDate": "2026-05-07T12:00:00.000Z",
      "molecularEntity": "string",
      "notes": "string",
      "objectName": "Ava Chen",
      "objectSymbol": "string",
      "originalCreatedDate": "2026-05-07T12:00:00.000Z",
      "qualifier": "string",
      "qualifier2": "string",
      "refRgdId": 1,
      "rgdObjectKey": 1,
      "speciesTypeKey": 1,
      "term": "string",
      "termAcc": "string",
      "variantNomenclature": "string",
      "withInfo": "string",
      "xrefSource": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alteration` | string | Alteration description. |
| `alterationLocation` | string | Alteration location. |
| `annotatedObjectRgdId` | number | RGD identifier for the annotated object. |
| `annotationExtension` | string | Annotation extension. |
| `aspect` | string | Ontology aspect. |
| `associatedWith` | string | Associated-with field. |
| `createdBy` | number | Creator identifier. |
| `createdDate` | date | Creation timestamp. |
| `dataSrc` | string | Provider data source. |
| `evidence` | string | Evidence code. |
| `geneProductFormId` | string | Gene product form identifier. |
| `key` | number | Internal annotation key. |
| `lastModifiedBy` | number | Last modifier identifier. |
| `lastModifiedDate` | date | Last modification timestamp. |
| `molecularEntity` | string | Molecular entity value. |
| `notes` | string | Provider notes. |
| `objectName` | string | Annotated object name. |
| `objectSymbol` | string | Annotated object symbol. |
| `originalCreatedDate` | date | Original creation timestamp. |
| `qualifier` | string | Primary qualifier. |
| `qualifier2` | string | Secondary qualifier. |
| `refRgdId` | number | Reference RGD identifier. |
| `rgdObjectKey` | number | Internal object key. |
| `speciesTypeKey` | number | Species type key. |
| `term` | string | Annotation term label. |
| `termAcc` | string | Ontology term accession. |
| `variantNomenclature` | string | Variant nomenclature string. |
| `withInfo` | string | With or from information. |
| `xrefSource` | string | Cross-reference source. |

## Native endpoint

Through the native Rat Genome Database API, this operation is `GET /annotations/:accId/:speciesTypeKey/:includeChildren` (base URL `https://rest.rgd.mcw.edu/rgdws`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-annotations-for-term.md) for the provider-specific parameters and requirements.

