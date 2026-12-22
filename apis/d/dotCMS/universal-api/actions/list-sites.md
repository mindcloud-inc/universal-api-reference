# DotCMS: List Sites

Retrieves accessible site records from DotCMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/dotCMS/actions/list-sites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DotCMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotCMS/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dotCMS/actions/list-sites/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "entity": [
        {
          "aliases": "string",
          "archived": true,
          "categoryId": "string",
          "contentTypeId": "string",
          "default": true,
          "dotAsset": true,
          "fileAsset": true,
          "folder": "string",
          "form": true,
          "host": "string",
          "hostname": "Ava Chen",
          "hostThumbnail": {},
          "htmlpage": true,
          "identifier": "string",
          "indexPolicyDependencies": "string",
          "inode": "string",
          "keyValue": true,
          "languageId": 1,
          "languageVariable": true,
          "live": true,
          "locked": true,
          "lowIndexPriority": true,
          "modDate": "2026-05-07T12:00:00.000Z",
          "modUser": "string",
          "name": "Ava Chen",
          "new": true,
          "owner": "string",
          "parent": true,
          "permissionId": "string",
          "permissionType": "string",
          "persona": true,
          "sortOrder": 1,
          "structureInode": "string",
          "systemHost": true,
          "tagStorage": "string",
          "title": "string",
          "titleImage": {},
          "type": "string",
          "vanityUrl": true,
          "variantId": "string",
          "versionId": "string",
          "working": true
        }
      ],
      "pagination": {
        "currentPage": 1,
        "perPage": 1,
        "totalEntries": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entity[].aliases` | string |  |
| `entity[].archived` | boolean |  |
| `entity[].categoryId` | string |  |
| `entity[].contentTypeId` | string |  |
| `entity[].default` | boolean |  |
| `entity[].dotAsset` | boolean |  |
| `entity[].fileAsset` | boolean |  |
| `entity[].folder` | string |  |
| `entity[].form` | boolean |  |
| `entity[].host` | string |  |
| `entity[].hostname` | string |  |
| `entity[].hostThumbnail` | object |  |
| `entity[].htmlpage` | boolean |  |
| `entity[].identifier` | string |  |
| `entity[].indexPolicyDependencies` | string |  |
| `entity[].inode` | string |  |
| `entity[].keyValue` | boolean |  |
| `entity[].languageId` | number |  |
| `entity[].languageVariable` | boolean |  |
| `entity[].live` | boolean |  |
| `entity[].locked` | boolean |  |
| `entity[].lowIndexPriority` | boolean |  |
| `entity[].modDate` | date |  |
| `entity[].modUser` | string |  |
| `entity[].name` | string |  |
| `entity[].new` | boolean |  |
| `entity[].owner` | string |  |
| `entity[].parent` | boolean |  |
| `entity[].permissionId` | string |  |
| `entity[].permissionType` | string |  |
| `entity[].persona` | boolean |  |
| `entity[].sortOrder` | number |  |
| `entity[].structureInode` | string |  |
| `entity[].systemHost` | boolean |  |
| `entity[].tagStorage` | string |  |
| `entity[].title` | string |  |
| `entity[].titleImage` | object |  |
| `entity[].type` | string |  |
| `entity[].vanityUrl` | boolean |  |
| `entity[].variantId` | string |  |
| `entity[].versionId` | string |  |
| `entity[].working` | boolean |  |
| `pagination.currentPage` | number |  |
| `pagination.perPage` | number |  |
| `pagination.totalEntries` | number |  |

## Native endpoint

Through the native DotCMS API, this operation is `GET /api/v1/site` (base URL `https://demo.dotcms.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sites.md) for the provider-specific parameters and requirements.

