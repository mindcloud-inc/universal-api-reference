# Zoho Campaigns: List Mailing Lists

Retrieves mailing lists from Zoho Campaigns.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-mailing-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Campaigns `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-mailing-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-mailing-lists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sort` | list | no | Sort direction for the returned mailing lists. One of: `asc`, `desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdTime": "string",
      "createdTimeGmt": "string",
      "date": "string",
      "deletable": "string",
      "editable": "string",
      "isPublic": "string",
      "issmart": "string",
      "listCampaignsCount": "string",
      "listCreatedDate": "string",
      "listCreatedTime": "string",
      "listdesc": "string",
      "listdgs": "string",
      "listkey": "string",
      "listname": "Ava Chen",
      "listnotifications": "string",
      "listtype": "string",
      "listunino": "string",
      "lockstatus": "string",
      "noofbouncecnt": "string",
      "noofcontacts": "string",
      "noofunsubcnt": "string",
      "otherslist": "string",
      "owner": "string",
      "segments": {},
      "sentcnt": "string",
      "servicetype": "string",
      "sno": "string",
      "updatedTimeGmt": "string",
      "zuid": "string",
      "zx": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | string |  |
| `createdTimeGmt` | string |  |
| `date` | string |  |
| `deletable` | string |  |
| `editable` | string |  |
| `isPublic` | string |  |
| `issmart` | string |  |
| `listCampaignsCount` | string |  |
| `listCreatedDate` | string |  |
| `listCreatedTime` | string |  |
| `listdesc` | string |  |
| `listdgs` | string |  |
| `listkey` | string |  |
| `listname` | string |  |
| `listnotifications` | string |  |
| `listtype` | string |  |
| `listunino` | string |  |
| `lockstatus` | string |  |
| `noofbouncecnt` | string |  |
| `noofcontacts` | string |  |
| `noofunsubcnt` | string |  |
| `otherslist` | string |  |
| `owner` | string |  |
| `segments` | object |  |
| `sentcnt` | string |  |
| `servicetype` | string |  |
| `sno` | string |  |
| `updatedTimeGmt` | string |  |
| `zuid` | string |  |
| `zx` | string |  |

## Native endpoint

Through the native Zoho Campaigns API, this operation is `GET /getmailinglists` (base URL `https://campaigns.zoho.com/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-mailing-lists.md) for the provider-specific parameters and requirements.

