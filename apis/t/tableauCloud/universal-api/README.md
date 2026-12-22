# <img src="https://images.mindcloud.co/apps/icons/images-3_1773940003339.png" alt="Tableau Cloud logo" width="28" height="28"> Tableau Cloud: Universal API

Query and manage Tableau Cloud projects, workbooks, views, data sources, flows, favorites, and subscriptions through the Tableau REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tableauCloud/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tableau.com/
- **Vendor API docs:** https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_ref.htm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Query Projects](actions/query-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/query-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (41)

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Add Workbook to Favorites](actions/add-workbook-to-favorites.md) | create | Adds a workbook to favorites in Tableau Cloud. |
| [Delete Workbook from Favorites](actions/delete-workbook-from-favorites.md) | delete | Deletes a workbook from favorites in Tableau Cloud. |
| [Get Favorites for User](actions/get-favorites-for-user.md) | read | Retrieves a user's favorites from Tableau Cloud. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Query Data Source Connections](actions/query-data-source-connections.md) | read | Retrieves data source connections from Tableau Cloud. |
| [Query Flow Connections](actions/query-flow-connections.md) | read | Retrieves flow connections from Tableau Cloud. |
| [Query Workbook Connections](actions/query-workbook-connections.md) | read | Retrieves workbook connections from Tableau Cloud. |
| [Update Data Source Connections](actions/update-data-source-connections.md) | update | Updates data source connections in Tableau Cloud. |
| [Update Workbook Connections](actions/update-workbook-connections.md) | update | Updates workbook connections in Tableau Cloud. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Download Data Source](actions/download-data-source.md) | read | Downloads a data source from Tableau Cloud as TDSX. |
| [Publish Data Source](actions/publish-data-source.md) | create | Publishes a data source to Tableau Cloud. |
| [Query Data Source](actions/query-data-source.md) | read | Retrieves a data source from Tableau Cloud. |
| [Query Data Sources](actions/query-data-sources.md) | read | Retrieves a list of data sources from Tableau Cloud. |
| [Update Data Source](actions/update-data-source.md) | update | Updates an existing data source in Tableau Cloud. |
| [Update Data Source Now](actions/update-data-source-now.md) | update | Refreshes a data source in Tableau Cloud. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recently Viewed for Site](actions/get-recently-viewed-for-site.md) | read | Retrieves recently viewed content from Tableau Cloud. |
| [Sign In](actions/sign-in.md) | read | Signs in to Tableau Cloud and returns an auth token. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Tableau Cloud. |
| [Query Projects](actions/query-projects.md) | read | Retrieves a list of projects from Tableau Cloud. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Tableau Cloud. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Workbook](actions/delete-workbook.md) | delete | Deletes a workbook from Tableau Cloud. |
| [Get Workbook](actions/get-workbook.md) | read | Retrieves a workbook from Tableau Cloud. |
| [Publish Workbook](actions/publish-workbook.md) | create | Publishes a workbook to Tableau Cloud. |
| [Query Workbooks for Site](actions/query-workbooks-for-site.md) | read | Retrieves site workbooks from Tableau Cloud. |
| [Query Workbooks for User](actions/query-workbooks-for-user.md) | read | Retrieves a user's workbooks from Tableau Cloud. |
| [Update Workbook Now](actions/update-workbook-now.md) | update | Refreshes a workbook in Tableau Cloud. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in Tableau Cloud. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from Tableau Cloud. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves a list of subscriptions from Tableau Cloud. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Get View](actions/get-view.md) | read | Retrieves a view from Tableau Cloud. |
| [Query View Data](actions/query-view-data.md) | read | Retrieves view data from Tableau Cloud as CSV. |
| [Query View Image](actions/query-view-image.md) | read | Retrieves a view image from Tableau Cloud. |
| [Query View PDF](actions/query-view-pdf.md) | read | Retrieves a view PDF from Tableau Cloud. |
| [Query Views for Site](actions/query-views-for-site.md) | read | Retrieves site views from Tableau Cloud. |
| [Query Views for Workbook](actions/query-views-for-workbook.md) | read | Retrieves workbook views from Tableau Cloud. |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Flow Run](actions/get-flow-run.md) | read | Retrieves a flow run from Tableau Cloud. |
| [Get Flow Runs](actions/get-flow-runs.md) | read | Retrieves flow runs from Tableau Cloud. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Flow](actions/delete-flow.md) | delete | Deletes a flow from Tableau Cloud. |
| [Publish Flow](actions/publish-flow.md) | create | Publishes a flow to Tableau Cloud. |
| [Query Flow](actions/query-flow.md) | read | Retrieves a flow from Tableau Cloud. |
| [Query Flows for User](actions/query-flows-for-user.md) | read | Retrieves a user's flows from Tableau Cloud. |
| [Run Flow Now](actions/run-flow-now.md) | create | Runs a flow in Tableau Cloud. |

