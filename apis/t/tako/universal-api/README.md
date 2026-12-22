# <img src="https://images.mindcloud.co/apps/icons/tako_1776959201839.png" alt="Tako logo" width="28" height="28"> Tako: Universal API

Tako is a search engine for visualizing and sharing the world's knowledge. This wrapper exposes Tako's stable API-key-authenticated search, visualization, export, file, and thin-viz endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tako/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tako.com
- **Vendor API docs:** https://docs.tako.com/documentation/getting-started/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tool Descriptions](actions/list-tool-descriptions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tako/actions/list-tool-descriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Connect File](actions/connect-file.md) | create | Connects a file to Tako for analysis. |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Tako. |
| [Get File](actions/get-file.md) | read | Retrieves file metadata from Tako. |
| [Get File Upload URL](actions/get-file-upload-url.md) | read | Retrieves a file upload URL from Tako. |
| [List Connected Files](actions/list-connected-files.md) | read | Retrieves connected files from Tako. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [External Query Stream](actions/external-query-stream.md) | read | Streams external query results from Tako. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Create Thin-Viz Card](actions/create-thin-viz-card.md) | create | Creates an embeddable Thin-Viz card in Tako. |
| [Export Knowledge Card to CSV](actions/export-knowledge-card-to-csv.md) | read | Exports a Tako knowledge card to CSV. |
| [Export Knowledge Card to PowerPoint](actions/export-knowledge-card-to-power-point.md) | read | Exports a Tako knowledge card to PowerPoint. |
| [Get Chart Insights](actions/get-chart-insights.md) | read | Retrieves insights from a Tako knowledge card chart. |
| [Search Knowledge](actions/search-knowledge.md) | read | Searches Tako Knowledge Cards with natural language. |
| [Visualize Dataset](actions/visualize-dataset.md) | create | Creates a knowledge card from your dataset in Tako. |
| [Visualize Dataset Stream](actions/visualize-dataset-stream.md) | create | Creates a knowledge card from your dataset in Tako as a stream. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Tool Descriptions](actions/list-tool-descriptions.md) | read | Retrieves tool descriptions from Tako. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Thin-Viz Default Schema](actions/get-thin-viz-default-schema.md) | read | Retrieves a Thin-Viz default schema from Tako. |
| [List Thin-Viz Default Schemas](actions/list-thin-viz-default-schemas.md) | read | Retrieves Thin-Viz default schemas from Tako. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Search People with Thin-Viz](actions/search-people-with-thin-viz.md) | create | Searches people with Thin-Viz in Tako. |

