# USAJOBS: Search Jobs By Position Title

Finds jobs in USAJOBS by position title.

```
POST https://connect.mindcloud.co/v2/universal/apps/uSAJOBS/actions/search-jobs-by-position-title/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a USAJOBS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSAJOBS/actions/search-jobs-by-position-title/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSAJOBS/actions/search-jobs-by-position-title/run', {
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
| `positionTitle` | string | no | Search by position title. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "matchedObjectDescriptor": {
        "applicationCloseDate": "string",
        "applyURI": [
          "string"
        ],
        "departmentName": "Ava Chen",
        "jobCategory": [
          {
            "code": "string",
            "name": "Ava Chen"
          }
        ],
        "jobGrade": [
          {
            "code": "string"
          }
        ],
        "organizationName": "Ava Chen",
        "positionEndDate": "string",
        "positionFormattedDescription": [
          {
            "label": "string",
            "labelDescription": "string"
          }
        ],
        "positionID": "string",
        "positionLocation": [
          {
            "cityName": "Ava Chen",
            "countryCode": "string",
            "countrySubDivisionCode": "string",
            "latitude": 1,
            "locationName": "Ava Chen",
            "longitude": 1
          }
        ],
        "positionLocationDisplay": "string",
        "positionOfferingType": [
          {
            "code": "string",
            "name": "Ava Chen"
          }
        ],
        "positionRemuneration": [
          {
            "description": "string",
            "maximumRange": "string",
            "minimumRange": "string",
            "rateIntervalCode": "string"
          }
        ],
        "positionSchedule": [
          {
            "code": "string",
            "name": "Ava Chen"
          }
        ],
        "positionStartDate": "string",
        "positionTitle": "string",
        "positionURI": "string",
        "publicationStartDate": "string",
        "qualificationSummary": "string",
        "subAgency": "string",
        "userArea": {
          "details": {
            "adjudicationType": [
              "string"
            ],
            "agencyContactEmail": "ava@example.com",
            "agencyMarketingStatement": "string",
            "announcementClosingType": "string",
            "applyOnlineUrl": "https://example.com",
            "bargainingUnitStatus": true,
            "benefits": "string",
            "benefitsDisplayDefaultText": true,
            "benefitsUrl": "https://example.com",
            "commuteDistance": "string",
            "detailStatusUrl": "https://example.com",
            "drugTestRequired": "string",
            "education": "string",
            "evaluations": "string",
            "financialDisclosure": true,
            "highGrade": "string",
            "hiringPath": [
              "string"
            ],
            "howToApply": "string",
            "jobSummary": "string",
            "lowGrade": "string",
            "majorDuties": [
              "string"
            ],
            "mCOTags": [
              "string"
            ],
            "organizationCodes": "string",
            "otherInformation": "string",
            "positionSensitivitiy": "string",
            "promotionPotential": "string",
            "relocation": "string",
            "remoteIndicator": true,
            "requiredDocuments": "string",
            "requirements": "string",
            "securityClearance": "string",
            "serviceType": "string",
            "subAgencyName": "Ava Chen",
            "teleworkEligible": true,
            "totalOpenings": "string",
            "travelCode": "string",
            "whatToExpectNext": "string",
            "whoMayApply": {
              "code": "string",
              "name": "Ava Chen"
            },
            "withinArea": "string"
          },
          "isRadialSearch": true
        }
      },
      "matchedObjectId": "string",
      "relevanceRank": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `matchedObjectDescriptor.applicationCloseDate` | string |  |
| `matchedObjectDescriptor.applyURI[]` | string |  |
| `matchedObjectDescriptor.departmentName` | string |  |
| `matchedObjectDescriptor.jobCategory[].code` | string |  |
| `matchedObjectDescriptor.jobCategory[].name` | string |  |
| `matchedObjectDescriptor.jobGrade[].code` | string |  |
| `matchedObjectDescriptor.organizationName` | string |  |
| `matchedObjectDescriptor.positionEndDate` | string |  |
| `matchedObjectDescriptor.positionFormattedDescription[].label` | string |  |
| `matchedObjectDescriptor.positionFormattedDescription[].labelDescription` | string |  |
| `matchedObjectDescriptor.positionID` | string |  |
| `matchedObjectDescriptor.positionLocation[].cityName` | string |  |
| `matchedObjectDescriptor.positionLocation[].countryCode` | string |  |
| `matchedObjectDescriptor.positionLocation[].countrySubDivisionCode` | string |  |
| `matchedObjectDescriptor.positionLocation[].latitude` | number |  |
| `matchedObjectDescriptor.positionLocation[].locationName` | string |  |
| `matchedObjectDescriptor.positionLocation[].longitude` | number |  |
| `matchedObjectDescriptor.positionLocationDisplay` | string |  |
| `matchedObjectDescriptor.positionOfferingType[].code` | string |  |
| `matchedObjectDescriptor.positionOfferingType[].name` | string |  |
| `matchedObjectDescriptor.positionRemuneration[].description` | string |  |
| `matchedObjectDescriptor.positionRemuneration[].maximumRange` | string |  |
| `matchedObjectDescriptor.positionRemuneration[].minimumRange` | string |  |
| `matchedObjectDescriptor.positionRemuneration[].rateIntervalCode` | string |  |
| `matchedObjectDescriptor.positionSchedule[].code` | string |  |
| `matchedObjectDescriptor.positionSchedule[].name` | string |  |
| `matchedObjectDescriptor.positionStartDate` | string |  |
| `matchedObjectDescriptor.positionTitle` | string |  |
| `matchedObjectDescriptor.positionURI` | string |  |
| `matchedObjectDescriptor.publicationStartDate` | string |  |
| `matchedObjectDescriptor.qualificationSummary` | string |  |
| `matchedObjectDescriptor.subAgency` | string |  |
| `matchedObjectDescriptor.userArea.details.adjudicationType[]` | string |  |
| `matchedObjectDescriptor.userArea.details.agencyContactEmail` | string |  |
| `matchedObjectDescriptor.userArea.details.agencyMarketingStatement` | string |  |
| `matchedObjectDescriptor.userArea.details.announcementClosingType` | string |  |
| `matchedObjectDescriptor.userArea.details.applyOnlineUrl` | string |  |
| `matchedObjectDescriptor.userArea.details.bargainingUnitStatus` | boolean |  |
| `matchedObjectDescriptor.userArea.details.benefits` | string |  |
| `matchedObjectDescriptor.userArea.details.benefitsDisplayDefaultText` | boolean |  |
| `matchedObjectDescriptor.userArea.details.benefitsUrl` | string |  |
| `matchedObjectDescriptor.userArea.details.commuteDistance` | string |  |
| `matchedObjectDescriptor.userArea.details.detailStatusUrl` | string |  |
| `matchedObjectDescriptor.userArea.details.drugTestRequired` | string |  |
| `matchedObjectDescriptor.userArea.details.education` | string |  |
| `matchedObjectDescriptor.userArea.details.evaluations` | string |  |
| `matchedObjectDescriptor.userArea.details.financialDisclosure` | boolean |  |
| `matchedObjectDescriptor.userArea.details.highGrade` | string |  |
| `matchedObjectDescriptor.userArea.details.hiringPath[]` | string |  |
| `matchedObjectDescriptor.userArea.details.howToApply` | string |  |
| `matchedObjectDescriptor.userArea.details.jobSummary` | string |  |
| `matchedObjectDescriptor.userArea.details.lowGrade` | string |  |
| `matchedObjectDescriptor.userArea.details.majorDuties[]` | string |  |
| `matchedObjectDescriptor.userArea.details.mCOTags[]` | string |  |
| `matchedObjectDescriptor.userArea.details.organizationCodes` | string |  |
| `matchedObjectDescriptor.userArea.details.otherInformation` | string |  |
| `matchedObjectDescriptor.userArea.details.positionSensitivitiy` | string |  |
| `matchedObjectDescriptor.userArea.details.promotionPotential` | string |  |
| `matchedObjectDescriptor.userArea.details.relocation` | string |  |
| `matchedObjectDescriptor.userArea.details.remoteIndicator` | boolean |  |
| `matchedObjectDescriptor.userArea.details.requiredDocuments` | string |  |
| `matchedObjectDescriptor.userArea.details.requirements` | string |  |
| `matchedObjectDescriptor.userArea.details.securityClearance` | string |  |
| `matchedObjectDescriptor.userArea.details.serviceType` | string |  |
| `matchedObjectDescriptor.userArea.details.subAgencyName` | string |  |
| `matchedObjectDescriptor.userArea.details.teleworkEligible` | boolean |  |
| `matchedObjectDescriptor.userArea.details.totalOpenings` | string |  |
| `matchedObjectDescriptor.userArea.details.travelCode` | string |  |
| `matchedObjectDescriptor.userArea.details.whatToExpectNext` | string |  |
| `matchedObjectDescriptor.userArea.details.whoMayApply.code` | string |  |
| `matchedObjectDescriptor.userArea.details.whoMayApply.name` | string |  |
| `matchedObjectDescriptor.userArea.details.withinArea` | string |  |
| `matchedObjectDescriptor.userArea.isRadialSearch` | boolean |  |
| `matchedObjectId` | string |  |
| `relevanceRank` | number |  |

## Native endpoint

Through the native USAJOBS API, this operation is `GET /api/Search` (base URL `https://data.usajobs.gov`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-jobs-by-position-title.md) for the provider-specific parameters and requirements.

