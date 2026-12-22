# National Science Foundation Universal API Examples

These examples use the MindCloud API key and National Science Foundation connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Awards

Finds awards in National Science Foundation by search criteria.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalScienceFoundation/actions/search-awards/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nationalScienceFoundation/actions/search-awards/run', {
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
      "abstractText": "string",
      "activeAwd": "string",
      "agency": "string",
      "awardAgencyCode": "string",
      "awardee": "string",
      "awardeeAddress": "string",
      "awardeeCity": "string",
      "awardeeCountryCode": "string",
      "awardeeDistrict": "string",
      "awardeeDistrictCode": "string",
      "awardeeName": "Ava Chen",
      "awardeePhone": "string",
      "awardeeStateCode": "string",
      "awardeeZipCode": "string",
      "cfdaNumber": "string",
      "date": "string",
      "dirAbbr": "string",
      "divAbbr": "string",
      "estimatedTotalAmt": "string",
      "expDate": "string",
      "fundAgencyCode": "string",
      "fundProgramName": "Ava Chen",
      "fundsObligated": [
        "string"
      ],
      "fundsObligatedAmt": "string",
      "histAwd": "string",
      "id": "string",
      "initAmendmentDate": "string",
      "latestAmendmentDate": "string",
      "managingPec": "string",
      "orgCodeDir": "string",
      "orgCodeDiv": "string",
      "orgLongName": "Ava Chen",
      "orgLongName2": "Ava Chen",
      "orgUrl": "https://example.com",
      "parentUeiNumber": "string",
      "pdPIName": "Ava Chen",
      "perfAddress": "string",
      "perfCity": "string",
      "perfCountryCode": "string",
      "perfDistrict": "string",
      "perfDistrictCode": "string",
      "perfLocation": "string",
      "perfStateCode": "string",
      "perfZipCode": "string",
      "pi": [
        "string"
      ],
      "piEmail": "ava@example.com",
      "piFirstName": "Ava",
      "piLastName": "Chen",
      "piMiddeInitial": "string",
      "poEmail": "ava@example.com",
      "poName": "Ava Chen",
      "poPhone": "string",
      "primaryProgram": [
        "string"
      ],
      "progEleCode": "string",
      "program": "string",
      "progRefCode": "string",
      "projectOutComesReport": "string",
      "publicAccessMandate": "string",
      "startDate": "string",
      "title": "string",
      "transType": "string",
      "ueiNumber": "string"
    }
  ],
  "meta": {}
}
```

See the full [Search Awards action reference](actions/search-awards.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nationalScienceFoundation/latest/actions/search-awards).
