# Calibre: List Integrations

Retrieves integrations for a site from Calibre.

```
POST https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-integrations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calibre `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-integrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.site": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-integrations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.site": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.site` | string | yes |  |
| `variables.first` | number | no | Default: `20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organisation": {
        "site": {
          "integrationsList": {
            "nodes": [
              {
                "events": [
                  "string"
                ],
                "isDisabled": true,
                "provider": "string",
                "secret": "string",
                "url": "https://example.com",
                "uuid": "string"
              }
            ],
            "pageInfo": {
              "endCursor": "string",
              "hasNextPage": true,
              "hasPreviousPage": true,
              "startCursor": "string"
            }
          }
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `organisation.site.integrationsList.nodes[].events[]` | string |  |
| `organisation.site.integrationsList.nodes[].isDisabled` | boolean |  |
| `organisation.site.integrationsList.nodes[].provider` | string |  |
| `organisation.site.integrationsList.nodes[].secret` | string |  |
| `organisation.site.integrationsList.nodes[].url` | string |  |
| `organisation.site.integrationsList.nodes[].uuid` | string |  |
| `organisation.site.integrationsList.pageInfo.endCursor` | string |  |
| `organisation.site.integrationsList.pageInfo.hasNextPage` | boolean |  |
| `organisation.site.integrationsList.pageInfo.hasPreviousPage` | boolean |  |
| `organisation.site.integrationsList.pageInfo.startCursor` | string |  |

## Native endpoint

Through the native Calibre API, this operation is `POST /graphql` (base URL `https://api.calibreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-integrations.md) for the provider-specific parameters and requirements.

