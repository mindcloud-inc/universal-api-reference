# Zoho Campaigns Universal API Examples

These examples use the MindCloud API key and Zoho Campaigns connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Mailing Lists

Retrieves mailing lists from Zoho Campaigns.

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

Example response:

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

See the full [List Mailing Lists action reference](actions/list-mailing-lists.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zohoCampaigns/latest/actions/list-mailing-lists).

## Add List Contacts in Bulk

Adds contacts to a Zoho Campaigns list in bulk.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/add-list-contacts-in-bulk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listKey": "string",
    "emailIds": "alice@example.com,bob@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/add-list-contacts-in-bulk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listKey": "string",
      "emailIds": "alice@example.com,bob@example.com"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "existingContacts": [
        "string"
      ],
      "ignoredContacts": [
        "string"
      ],
      "listkey": "string",
      "listname": "Ava Chen",
      "readdContacts": [
        "string"
      ],
      "status": "string",
      "url": "https://example.com",
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add List Contacts in Bulk action reference](actions/add-list-contacts-in-bulk.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zohoCampaigns/latest/actions/add-list-contacts-in-bulk).
