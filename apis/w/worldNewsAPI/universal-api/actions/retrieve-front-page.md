# World News API: Retrieve Front Page

Retrieves a newspaper front page from World News API.

```
POST https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/retrieve-front-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a World News API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/retrieve-front-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/retrieve-front-page/run', {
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
| `date` | date | no | Date of the newspaper front page to retrieve. |
| `sourceCountry` | string | no | Two-letter country code for the front page source. |
| `sourceName` | string | no | Provider source name for the newspaper front page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "front_page": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `front_page` | object | Front page metadata and image for the selected newspaper edition. |

## Native endpoint

Through the native World News API API, this operation is `GET /retrieve-front-page` (base URL `https://api.worldnewsapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-front-page.md) for the provider-specific parameters and requirements.

