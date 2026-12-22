# <img src="https://images.mindcloud.co/apps/icons/congressgov_1776175005404.png" alt="Congress.gov logo" width="28" height="28"> Congress.gov: Universal API

Retrieve congressional legislation, members, committees, and records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/congressgov/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.congress.gov
- **Vendor API docs:** https://github.com/LibraryOfCongress/api.congress.gov

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bills](actions/list-bills.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/list-bills/run" \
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

### Amendment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amendment](actions/get-amendment.md) | read | Retrieves an amendment from Congress.gov. |
| [List Amendments](actions/list-amendments.md) | read | Retrieves amendments from Congress.gov. |

### Amendment Action

| Action | Operation | Description |
| --- | --- | --- |
| [List Amendment Actions](actions/list-amendment-actions.md) | read | Retrieves actions for an amendment from Congress.gov. |

### Amendment Cosponsor

| Action | Operation | Description |
| --- | --- | --- |
| [List Amendment Cosponsors](actions/list-amendment-cosponsors.md) | read | Retrieves cosponsors for an amendment from Congress.gov. |

### Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bill](actions/get-bill.md) | read | Retrieves a bill from Congress.gov. |
| [List Bills](actions/list-bills.md) | read | Retrieves bills from Congress.gov. |
| [List Bills By Congress](actions/list-bills-by-congress.md) | read | Retrieves bills from a specific Congress in Congress.gov. |
| [List Bills By Congress And Type](actions/list-bills-by-congress-and-type.md) | read | Retrieves bills by Congress and bill type in Congress.gov. |

### Bill Action

| Action | Operation | Description |
| --- | --- | --- |
| [List Bill Actions](actions/list-bill-actions.md) | read | Retrieves actions for a bill from Congress.gov. |

### Bill Amendment

| Action | Operation | Description |
| --- | --- | --- |
| [List Bill Amendments](actions/list-bill-amendments.md) | read | Retrieves amendments for a bill from Congress.gov. |

### Bill Committee

| Action | Operation | Description |
| --- | --- | --- |
| [List Bill Committees](actions/list-bill-committees.md) | read | Retrieves committees for a bill from Congress.gov. |

### Bill Cosponsor

| Action | Operation | Description |
| --- | --- | --- |
| [List Bill Cosponsors](actions/list-bill-cosponsors.md) | read | Retrieves cosponsors for a bill from Congress.gov. |

### Bill Subject

| Action | Operation | Description |
| --- | --- | --- |
| [List Bill Subjects](actions/list-bill-subjects.md) | read | Retrieves subjects for a bill from Congress.gov. |

### Bill Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Bill Summaries](actions/list-bill-summaries.md) | read | Retrieves summaries for a bill from Congress.gov. |

### Bill Text Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Bill Text Versions](actions/list-bill-text-versions.md) | read | Retrieves text versions for a bill from Congress.gov. |

### Bill Title

| Action | Operation | Description |
| --- | --- | --- |
| [List Bill Titles](actions/list-bill-titles.md) | read | Retrieves titles for a bill from Congress.gov. |

### Committee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Committee](actions/get-committee.md) | read | Retrieves a committee from Congress.gov. |
| [List Committees](actions/list-committees.md) | read | Retrieves committees from Congress.gov. |

### Committee Bill

| Action | Operation | Description |
| --- | --- | --- |
| [List Committee Bills](actions/list-committee-bills.md) | read | Retrieves bills for a committee from Congress.gov. |

### Committee Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [List Committee Meetings](actions/list-committee-meetings.md) | read | Retrieves committee meetings from Congress.gov. |

### Committee Print

| Action | Operation | Description |
| --- | --- | --- |
| [Get Committee Print](actions/get-committee-print.md) | read | Retrieves a committee print from Congress.gov. |
| [List Committee Prints](actions/list-committee-prints.md) | read | Retrieves committee prints from Congress.gov. |

### Committee Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Committee Report](actions/get-committee-report.md) | read | Retrieves a committee report from Congress.gov. |
| [List Committee Reports](actions/list-committee-reports.md) | read | Retrieves committee reports from Congress.gov. |

### Congress

| Action | Operation | Description |
| --- | --- | --- |
| [Get Congress](actions/get-congress.md) | read | Retrieves a Congress session from Congress.gov. |
| [Get Current Congress](actions/get-current-congress.md) | read | Retrieves the current Congress from Congress.gov. |
| [List Congresses](actions/list-congresses.md) | read | Retrieves Congress sessions from Congress.gov. |

### Hearing

| Action | Operation | Description |
| --- | --- | --- |
| [List Hearings](actions/list-hearings.md) | read | Retrieves hearings from Congress.gov. |

### Law

| Action | Operation | Description |
| --- | --- | --- |
| [Get Law](actions/get-law.md) | read | Retrieves a law from Congress.gov. |
| [List Laws By Congress](actions/list-laws-by-congress.md) | read | Retrieves laws from a specific Congress in Congress.gov. |
| [List Laws By Congress And Type](actions/list-laws-by-congress-and-type.md) | read | Retrieves laws by Congress and law type in Congress.gov. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member](actions/get-member.md) | read | Retrieves a member from Congress.gov. |
| [List Members](actions/list-members.md) | read | Retrieves members from Congress.gov. |
| [List Members By Congress](actions/list-members-by-congress.md) | read | Retrieves members for a specific Congress in Congress.gov. |

### Member Cosponsored Legislation

| Action | Operation | Description |
| --- | --- | --- |
| [List Member Cosponsored Legislation](actions/list-member-cosponsored-legislation.md) | read | Retrieves legislation cosponsored by a member in Congress.gov. |

### Member Sponsored Legislation

| Action | Operation | Description |
| --- | --- | --- |
| [List Member Sponsored Legislation](actions/list-member-sponsored-legislation.md) | read | Retrieves legislation sponsored by a member in Congress.gov. |

### Related Bill

| Action | Operation | Description |
| --- | --- | --- |
| [List Related Bills](actions/list-related-bills.md) | read | Retrieves related bills for a bill from Congress.gov. |

### Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Summaries](actions/list-summaries.md) | read | Retrieves bill summaries from Congress.gov. |
| [List Summaries By Congress](actions/list-summaries-by-congress.md) | read | Retrieves bill summaries from a specific Congress in Congress.gov. |
| [List Summaries By Congress And Bill Type](actions/list-summaries-by-congress-and-bill-type.md) | read | Retrieves bill summaries by Congress and bill type in Congress.gov. |

