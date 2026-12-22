# <img src="https://images.mindcloud.co/apps/icons/spreadsheet-web-hub_1774382626076.png" alt="SpreadsheetWeb Hub logo" width="28" height="28"> SpreadsheetWeb Hub: Universal API

Run calculations and manage SpreadsheetWeb Hub applications, users, and tags

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/spreadsheetWebHub/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.spreadsheetweb.com
- **Vendor API docs:** https://api.spreadsheetweb.com/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Calculate Multiple](actions/calculate-multiple.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/calculate-multiple/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "request.applicationId": "string",
    "request.workspaceId": "string"
  }
}'
```

## Actions (24)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application](actions/get-application.md) | read | Retrieves an application from SpreadsheetWeb Hub. |
| [Get Application by Slug](actions/get-application-by-slug.md) | read | Retrieves an application from SpreadsheetWeb Hub by slug. |
| [List Application Tag Relationships](actions/list-application-tag-relationships.md) | read | Retrieves application tag relationships from SpreadsheetWeb Hub. |
| [List Applications](actions/list-applications.md) | read | Retrieves applications from a SpreadsheetWeb Hub workspace. |
| [List Applications by IDs](actions/list-applications-by-ids.md) | read | Retrieves multiple applications from SpreadsheetWeb Hub by ID. |

### Calculation

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Multiple](actions/calculate-multiple.md) | read | Performs multiple calculations in SpreadsheetWeb Hub. |
| [Calculate Multiple Async](actions/calculate-multiple-async.md) | read | Performs multiple asynchronous calculations in SpreadsheetWeb Hub. |
| [Calculate Single](actions/calculate-single.md) | read | Performs a single calculation in SpreadsheetWeb Hub. |
| [Calculate Single Simple](actions/calculate-single-simple.md) | read | Performs a simplified single calculation in SpreadsheetWeb Hub. |
| [Get Calculation Progress](actions/get-calculation-progress.md) | read | Retrieves calculation progress from SpreadsheetWeb Hub. |
| [Prepopulate Instance](actions/prepopulate-instance.md) | read | Prepopulates an application instance in SpreadsheetWeb Hub. |

### Data Share

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data Share Link](actions/create-data-share-link.md) | create | Creates a new data share link in SpreadsheetWeb Hub. |
| [Delete Data Share Link](actions/delete-data-share-link.md) | delete | Deletes an existing data share link from SpreadsheetWeb Hub. |
| [List Data Share Links](actions/list-data-share-links.md) | read | Retrieves data share links from SpreadsheetWeb Hub. |
| [Update Data Share Link](actions/update-data-share-link.md) | update | Updates an existing data share link in SpreadsheetWeb Hub. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace Invite](actions/create-workspace-invite.md) | create | Creates a new workspace invite in SpreadsheetWeb Hub. |
| [List Workspace Invites](actions/list-workspace-invites.md) | read | Retrieves workspace invites from SpreadsheetWeb Hub. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in SpreadsheetWeb Hub. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from SpreadsheetWeb Hub. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from SpreadsheetWeb Hub. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from a SpreadsheetWeb Hub workspace. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in SpreadsheetWeb Hub. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from SpreadsheetWeb Hub. |
| [List Users](actions/list-users.md) | read | Retrieves users from a SpreadsheetWeb Hub workspace. |

