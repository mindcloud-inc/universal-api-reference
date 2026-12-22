# Grants.gov Universal API Examples

These examples use the MindCloud API key and Grants.gov connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Fetch Opportunity

Retrieves grant opportunity details from Grants.gov by opportunity ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grantsgov/actions/fetch-opportunity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "opportunityId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grantsgov/actions/fetch-opportunity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "opportunityId": 1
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
      "agencyDetails": {},
      "assistCompatible": true,
      "assistURL": "https://example.com",
      "cfdas": [
        {}
      ],
      "closedOpportunityPkgs": [
        {}
      ],
      "docType": "string",
      "draftMode": "string",
      "errorMessages": [
        "string"
      ],
      "flag2006": "string",
      "id": 1,
      "listed": "string",
      "opportunityCategory": {},
      "opportunityNumber": "string",
      "opportunityPkgs": [
        {}
      ],
      "opportunityTitle": "string",
      "originalDueDate": "string",
      "originalDueDateDesc": "string",
      "ost": "string",
      "owningAgencyCode": "string",
      "relatedOpps": [
        {}
      ],
      "revision": 1,
      "synopsis": {},
      "synopsisAttachmentFolders": [
        {}
      ],
      "synopsisDocumentURLs": [
        {}
      ],
      "topAgencyDetails": {}
    }
  ],
  "meta": {}
}
```

See the full [Fetch Opportunity action reference](actions/fetch-opportunity.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/grantsgov/latest/actions/fetch-opportunity).
