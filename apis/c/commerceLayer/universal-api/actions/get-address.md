# Commerce Layer: Get Address



```
POST https://connect.mindcloud.co/v2/universal/apps/commerceLayer/actions/get-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Commerce Layer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commerceLayer/actions/get-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "dPoNuakLZk"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/commerceLayer/actions/get-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "dPoNuakLZk"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ID of the address to retrieve. Example: `dPoNuakLZk`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "business": true,
        "city": "string",
        "country_code": "string",
        "created_at": "2026-05-07T12:00:00.000Z",
        "first_name": "Ava",
        "full_address": "string",
        "full_name": "Ava Chen",
        "is_geocoded": true,
        "is_localized": true,
        "last_name": "Chen",
        "line_1": "string",
        "name": "Ava Chen",
        "phone": "string",
        "updated_at": "2026-05-07T12:00:00.000Z",
        "zip_code": "string"
      },
      "id": "string",
      "links": {
        "self": "https://example.com"
      },
      "meta": {
        "mode": "string",
        "organization_id": "string",
        "trace_id": "string"
      },
      "relationships": {
        "event_stores": {
          "links": {
            "related": "https://example.com",
            "self": "https://example.com"
          }
        },
        "events": {
          "links": {
            "related": "https://example.com",
            "self": "https://example.com"
          }
        },
        "geocoder": {
          "links": {
            "related": "https://example.com",
            "self": "https://example.com"
          }
        },
        "tags": {
          "links": {
            "related": "https://example.com",
            "self": "https://example.com"
          }
        },
        "versions": {
          "links": {
            "related": "https://example.com",
            "self": "https://example.com"
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.business` | boolean |  |
| `attributes.city` | string |  |
| `attributes.country_code` | string |  |
| `attributes.created_at` | date |  |
| `attributes.first_name` | string |  |
| `attributes.full_address` | string |  |
| `attributes.full_name` | string |  |
| `attributes.is_geocoded` | boolean |  |
| `attributes.is_localized` | boolean |  |
| `attributes.last_name` | string |  |
| `attributes.line_1` | string |  |
| `attributes.name` | string |  |
| `attributes.phone` | string |  |
| `attributes.updated_at` | date |  |
| `attributes.zip_code` | string |  |
| `id` | string |  |
| `links.self` | string |  |
| `meta.mode` | string |  |
| `meta.organization_id` | string |  |
| `meta.trace_id` | string |  |
| `relationships.event_stores.links.related` | string |  |
| `relationships.event_stores.links.self` | string |  |
| `relationships.events.links.related` | string |  |
| `relationships.events.links.self` | string |  |
| `relationships.geocoder.links.related` | string |  |
| `relationships.geocoder.links.self` | string |  |
| `relationships.tags.links.related` | string |  |
| `relationships.tags.links.self` | string |  |
| `relationships.versions.links.related` | string |  |
| `relationships.versions.links.self` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Commerce Layer API, this operation is `GET /api/addresses/:id` (base URL `{{credentials.coreApiEndpoint}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-address.md) for the provider-specific parameters and requirements.

