# <img src="https://images.mindcloud.co/apps/icons/idu-j9mmj-yb-1777933212174_1777933226472.jpeg" alt="USAJOBS logo" width="28" height="28"> USAJOBS: Universal API

Search and retrieve federal job opportunities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uSAJOBS/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.usajobs.gov
- **Vendor API docs:** https://developer.usajobs.gov/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Developer Jobs](actions/search-developer-jobs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSAJOBS/actions/search-developer-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Announcements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historic Announcement Text](actions/get-historic-announcement-text.md) | read | Retrieves historic announcement text from USAJOBS. |

### Job Posting

| Action | Operation | Description |
| --- | --- | --- |
| [Search Developer Jobs](actions/search-developer-jobs.md) | read | Finds developer job postings in USAJOBS. |

### Job Postings

| Action | Operation | Description |
| --- | --- | --- |
| [List Historic Job Announcements](actions/list-historic-job-announcements.md) | read | Retrieves historic job announcements from USAJOBS. |
| [List Occupational Series](actions/list-occupational-series.md) | read | Retrieves occupational series codes from USAJOBS. |
| [Search Jobs](actions/search-jobs.md) | read | Finds job postings listed in USAJOBS. |
| [Search Jobs By Agency](actions/search-jobs-by-agency.md) | read | Finds jobs in USAJOBS by agency. |
| [Search Jobs By Candidate Eligibility](actions/search-jobs-by-candidate-eligibility.md) | read | Finds jobs in USAJOBS by candidate eligibility. |
| [Search Jobs By Hiring Path](actions/search-jobs-by-hiring-path.md) | read | Finds jobs in USAJOBS by hiring path. |
| [Search Jobs By Location](actions/search-jobs-by-location.md) | read | Finds jobs in USAJOBS by location. |
| [Search Jobs By Location Radius](actions/search-jobs-by-location-radius.md) | read | Finds jobs in USAJOBS within a location radius. |
| [Search Jobs By Occupational Series](actions/search-jobs-by-occupational-series.md) | read | Finds jobs in USAJOBS by occupational series. |
| [Search Jobs By Pay Grade Range](actions/search-jobs-by-pay-grade-range.md) | read | Finds jobs in USAJOBS by pay grade range. |
| [Search Jobs By Position Title](actions/search-jobs-by-position-title.md) | read | Finds jobs in USAJOBS by position title. |
| [Search Jobs By Salary Range](actions/search-jobs-by-salary-range.md) | read | Finds jobs in USAJOBS by salary range. |
| [Search Jobs By Schedule](actions/search-jobs-by-schedule.md) | read | Finds jobs in USAJOBS by schedule type. |
| [Search Jobs By Security Clearance](actions/search-jobs-by-security-clearance.md) | read | Finds jobs in USAJOBS by security clearance. |
| [Search Jobs By Travel Requirement](actions/search-jobs-by-travel-requirement.md) | read | Finds jobs in USAJOBS by travel requirement. |
| [Search Jobs By Work Type](actions/search-jobs-by-work-type.md) | read | Finds jobs in USAJOBS by work type. |
| [Search Mission Critical Jobs](actions/search-mission-critical-jobs.md) | read | Finds mission critical jobs in USAJOBS. |
| [Search Recently Posted Jobs](actions/search-recently-posted-jobs.md) | read | Finds recently posted jobs in USAJOBS. |
| [Search Remote Jobs](actions/search-remote-jobs.md) | read | Finds remote job postings in USAJOBS. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [List Announcement Closing Types](actions/list-announcement-closing-types.md) | read |  |
| [List Cyber Work Groupings](actions/list-cyber-work-groupings.md) | read | Retrieves cyber work groupings from USAJOBS. |
| [List Cyber Work Roles](actions/list-cyber-work-roles.md) | read | Retrieves cyber work roles from USAJOBS. |
| [List Hiring Paths](actions/list-hiring-paths.md) | read | Retrieves hiring path codes from USAJOBS. |
| [List Mission Critical Codes](actions/list-mission-critical-codes.md) | read | Retrieves mission critical codes from USAJOBS. |
| [List Pay Plans](actions/list-pay-plans.md) | read | Retrieves pay plan codes from USAJOBS. |
| [List Position Offering Types](actions/list-position-offering-types.md) | read | Retrieves position offering types from USAJOBS. |
| [List Security Clearances](actions/list-security-clearances.md) | read | Retrieves security clearance codes from USAJOBS. |
| [List Service Types](actions/list-service-types.md) | read | Retrieves service type codes from USAJOBS. |
| [List Travel Percentages](actions/list-travel-percentages.md) | read | Retrieves travel percentage codes from USAJOBS. |
| [List Who May Apply Codes](actions/list-who-may-apply-codes.md) | read | Retrieves who may apply codes from USAJOBS. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves country code listings from USAJOBS. |
| [List Country Subdivisions](actions/list-country-subdivisions.md) | read | Retrieves country subdivision codes from USAJOBS. |
| [List Geographic Location Codes](actions/list-geographic-location-codes.md) | read | Retrieves geographic location codes from USAJOBS. |
| [List GSA Geo-Loc Codes](actions/list-gsa-geo-loc-codes.md) | read | Retrieves GSA geo-loc codes from USAJOBS. |
| [List Postal Codes](actions/list-postal-codes.md) | read | Retrieves postal code listings from USAJOBS. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [List Agencies](actions/list-agencies.md) | read | Retrieves agency subelement codes from USAJOBS. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Position Schedule Types](actions/list-position-schedule-types.md) | read | Retrieves position schedule types from USAJOBS. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Position Opening Statuses](actions/list-position-opening-statuses.md) | read | Retrieves position opening statuses from USAJOBS. |

