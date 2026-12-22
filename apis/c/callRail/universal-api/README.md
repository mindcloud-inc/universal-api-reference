# <img src="https://images.mindcloud.co/apps/icons/call-rail_1773337643077.png" alt="CallRail logo" width="28" height="28"> CallRail: Universal API

CallRail provides call tracking, form tracking, lead attribution, and conversation intelligence for marketers and agencies.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/callRail/latest
- **Category:** Marketing
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.callrail.com
- **Vendor API docs:** https://apidocs.callrail.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callRail/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from CallRail. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from CallRail. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call](actions/get-call.md) | read | Retrieves a call from CallRail. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from CallRail. |
| [Update Call](actions/update-call.md) | update | Updates a call in CallRail. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a company in CallRail. |
| [Disable Company](actions/disable-company.md) | delete | Disables a company in CallRail. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from CallRail. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from CallRail. |
| [Update Company](actions/update-company.md) | update | Updates a company in CallRail. |

### Form Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Submission](actions/create-form-submission.md) | create | Creates a form submission in CallRail. |
| [List Form Submissions](actions/list-form-submissions.md) | read | Retrieves form submissions from CallRail. |
| [Update Form Submission](actions/update-form-submission.md) | update | Updates a form submission in CallRail. |

### Page View

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Page Views](actions/list-call-page-views.md) | read | Retrieves page views for a CallRail call. |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Recording](actions/get-call-recording.md) | read | Retrieves a call recording from CallRail. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Call Data](actions/summarize-call-data.md) | read | Retrieves call summary data from CallRail. |
| [Summarize Call Data By Time Series](actions/summarize-call-data-by-time-series.md) | read | Retrieves call time-series summary data from CallRail. |
| [Summarize Form Data](actions/summarize-form-data.md) | read | Retrieves form summary data from CallRail. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a tag in CallRail. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from CallRail. |
| [Remove Tag](actions/remove-tag.md) | delete | Deletes a tag from CallRail. |
| [Update Tag](actions/update-tag.md) | update | Updates a tag in CallRail. |

