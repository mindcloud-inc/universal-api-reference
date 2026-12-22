# Bitly: Get Sorted Bitlinks

Retrieves sorted bitlinks for a group in Bitly.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-sorted-bitlinks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-sorted-bitlinks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupGuid": "string",
    "sort": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-sorted-bitlinks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupGuid": "string",
      "sort": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupGuid` | string | yes |  |
| `size` | number | no |  |
| `sort` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "links": [
        {
          "archived": true,
          "campaignIds": [
            "https://example.com"
          ],
          "clientId": "https://example.com",
          "createdAt": "https://example.com",
          "createdBy": "https://example.com",
          "customBitlinks": [
            "https://example.com"
          ],
          "deeplinks": [
            {
              "appGuid": "https://example.com",
              "appUriPath": "https://example.com",
              "bitlink": "https://example.com",
              "brandGuid": "https://example.com",
              "created": "https://example.com",
              "guid": "https://example.com",
              "installType": "https://example.com",
              "installUrl": "https://example.com",
              "modified": "https://example.com",
              "os": "https://example.com"
            }
          ],
          "expirationAt": "https://example.com",
          "id": "https://example.com",
          "launchpadIds": [
            "https://example.com"
          ],
          "link": "https://example.com",
          "longUrl": "https://example.com",
          "qrCodeIds": [
            "https://example.com"
          ],
          "tags": [
            "https://example.com"
          ],
          "title": "https://example.com"
        }
      ],
      "sortedLinks": [
        {
          "clicks": 1,
          "id": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `links[].archived` | boolean |  |
| `links[].campaignIds` | array<string> |  |
| `links[].clientId` | string |  |
| `links[].createdAt` | string |  |
| `links[].createdBy` | string |  |
| `links[].customBitlinks` | array<string> |  |
| `links[].deeplinks[].appGuid` | string |  |
| `links[].deeplinks[].appUriPath` | string |  |
| `links[].deeplinks[].bitlink` | string |  |
| `links[].deeplinks[].brandGuid` | string |  |
| `links[].deeplinks[].created` | string |  |
| `links[].deeplinks[].guid` | string |  |
| `links[].deeplinks[].installType` | string |  |
| `links[].deeplinks[].installUrl` | string |  |
| `links[].deeplinks[].modified` | string |  |
| `links[].deeplinks[].os` | string |  |
| `links[].expirationAt` | string |  |
| `links[].id` | string |  |
| `links[].launchpadIds` | array<string> |  |
| `links[].link` | string |  |
| `links[].longUrl` | string |  |
| `links[].qrCodeIds` | array<string> |  |
| `links[].tags` | array<string> |  |
| `links[].title` | string |  |
| `sortedLinks[].clicks` | number |  |
| `sortedLinks[].id` | string |  |

## Native endpoint

Through the native Bitly API, this operation is `GET /groups/:group_guid/bitlinks/:sort` (base URL `https://api-ssl.bitly.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sorted-bitlinks.md) for the provider-specific parameters and requirements.

