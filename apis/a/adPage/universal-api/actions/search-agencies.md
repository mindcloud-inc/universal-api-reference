# AdPage: Search Agencies

Finds agencies in AdPage by name.

```
POST https://connect.mindcloud.co/v2/universal/apps/adPage/actions/search-agencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AdPage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adPage/actions/search-agencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "AdPage"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adPage/actions/search-agencies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "AdPage"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Agency name to search for. Example: `AdPage`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "colors": {
        "dark": "string",
        "fifth": "string",
        "fourth": "string",
        "primary": "string",
        "secondary": "string"
      },
      "domains": {
        "application": "string",
        "projects": "string"
      },
      "images": {
        "icon": "string",
        "logo": "string"
      },
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `colors.dark` | string |  |
| `colors.fifth` | string |  |
| `colors.fourth` | string |  |
| `colors.primary` | string |  |
| `colors.secondary` | string |  |
| `domains.application` | string |  |
| `domains.projects` | string |  |
| `images.icon` | string |  |
| `images.logo` | string |  |
| `name` | string |  |

## Native endpoint

Through the native AdPage API, this operation is `POST /api/agency/search` (base URL `https://whitelabel.adpage.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-agencies.md) for the provider-specific parameters and requirements.

