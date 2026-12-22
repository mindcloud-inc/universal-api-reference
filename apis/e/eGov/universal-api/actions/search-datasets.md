# e-Gov: Search Datasets

Finds datasets in e-Gov by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGov/actions/search-datasets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a e-Gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGov/actions/search-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGov/actions/search-datasets/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | no | Solr query string. Leave blank to search all datasets. Default: `交通`. |
| `rows` | number | no | Maximum number of datasets to return. |
| `start` | number | no | Result offset. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fq` | string | no |  |
| `sort` | string | no |  |
| `facet` | boolean | no |  |
| `facet.mincount` | number | no |  |
| `facet.limit` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "author_email": "ava@example.com",
      "contactPoint": "string",
      "creator_user_id": "string",
      "distribution": "string",
      "extras": [
        {}
      ],
      "frequency_of_update": "string",
      "groups": [
        {}
      ],
      "id": "string",
      "index_id": "string",
      "isopen": true,
      "landingPage": "string",
      "license_id": "string",
      "license_title": "string",
      "maintainer": "string",
      "maintainer_email": "ava@example.com",
      "metadata_created": "2026-05-07T12:00:00.000Z",
      "metadata_modified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "notes": "string",
      "num_resources": 1,
      "num_tags": 1,
      "organization": {},
      "owner_org": "string",
      "private": true,
      "publisher": "string",
      "relationships_as_object": [
        "string"
      ],
      "relationships_as_subject": [
        "string"
      ],
      "resources": [
        {}
      ],
      "spatial": "string",
      "state": "string",
      "tags": [
        {}
      ],
      "temporal": "string",
      "title": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `author_email` | string |  |
| `contactPoint` | string |  |
| `creator_user_id` | string |  |
| `distribution` | string |  |
| `extras` | array<object> |  |
| `frequency_of_update` | string |  |
| `groups` | array<object> |  |
| `id` | string |  |
| `index_id` | string |  |
| `isopen` | boolean |  |
| `landingPage` | string |  |
| `license_id` | string |  |
| `license_title` | string |  |
| `maintainer` | string |  |
| `maintainer_email` | string |  |
| `metadata_created` | date |  |
| `metadata_modified` | date |  |
| `name` | string |  |
| `notes` | string |  |
| `num_resources` | number |  |
| `num_tags` | number |  |
| `organization` | object |  |
| `owner_org` | string |  |
| `private` | boolean |  |
| `publisher` | string |  |
| `relationships_as_object` | array<string> |  |
| `relationships_as_subject` | array<string> |  |
| `resources` | array<object> |  |
| `spatial` | string |  |
| `state` | string |  |
| `tags` | array<object> |  |
| `temporal` | string |  |
| `title` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native e-Gov API, this operation is `GET /package_search` (base URL `https://data.e-gov.go.jp/data/api/action`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-datasets.md) for the provider-specific parameters and requirements.

