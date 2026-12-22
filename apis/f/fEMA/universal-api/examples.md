# FEMA Universal API Examples

These examples use the MindCloud API key and FEMA connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Disaster Declarations Summaries

Retrieves disaster declaration summaries from FEMA.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-disaster-declarations-summaries/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-disaster-declarations-summaries/run', {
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
      "declarationDate": "string",
      "declarationRequestNumber": "string",
      "declarationTitle": "string",
      "declarationType": "string",
      "designatedArea": "string",
      "designatedIncidentTypes": "string",
      "disasterCloseoutDate": {},
      "disasterNumber": 1,
      "femaDeclarationString": "string",
      "fipsCountyCode": "string",
      "fipsStateCode": "string",
      "fyDeclared": 1,
      "hash": "string",
      "hmProgramDeclared": true,
      "iaProgramDeclared": true,
      "id": "string",
      "ihProgramDeclared": true,
      "incidentBeginDate": "string",
      "incidentEndDate": {},
      "incidentId": "string",
      "incidentType": "string",
      "lastIAFilingDate": {},
      "lastRefresh": "string",
      "paProgramDeclared": true,
      "placeCode": "string",
      "region": 1,
      "state": "string",
      "tribalRequest": true
    }
  ],
  "meta": {}
}
```

See the full [List Disaster Declarations Summaries action reference](actions/list-disaster-declarations-summaries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fEMA/latest/actions/list-disaster-declarations-summaries).
