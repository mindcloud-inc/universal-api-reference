# Frameshift: Get Variant Set

Retrieves variant set details from Frameshift.

```
POST https://connect.mindcloud.co/v2/universal/apps/frameshift/actions/get-variant-set/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frameshift `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frameshift/actions/get-variant-set/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "variantSetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frameshift/actions/get-variant-set/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "variantSetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Resource identifier for the project to access |
| `variantSetId` | string | yes | Resource identifier for the variant set to access |
| `includeVariantData` | boolean | no | If true, all data for the variants in the set will be returned. |
| `includeGenotypeData` | boolean | no | If true, genotype data will be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clinvar_annotation_version_id_a": 1,
      "clinvar_annotation_version_id_b": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": 1,
      "is_public_to_project": true,
      "is_watchlist": true,
      "name": "Ava Chen",
      "project_id": 1,
      "selected_variant_annotation_version_ids": [
        1
      ],
      "updated_at": "2026-05-07T12:00:00.000Z",
      "user_id": 1,
      "variant_ids": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clinvar_annotation_version_id_a` | number |  |
| `clinvar_annotation_version_id_b` | number |  |
| `created_at` | date |  |
| `description` | string |  |
| `id` | number |  |
| `is_public_to_project` | boolean |  |
| `is_watchlist` | boolean |  |
| `name` | string |  |
| `project_id` | number |  |
| `selected_variant_annotation_version_ids` | array<number> |  |
| `updated_at` | date |  |
| `user_id` | number |  |
| `variant_ids` | array<number> |  |

## Native endpoint

Through the native Frameshift API, this operation is `GET /v1/projects/:project_id/variants/sets/:variant_set_id` (base URL `https://mosaic.frameshift.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-variant-set.md) for the provider-specific parameters and requirements.

