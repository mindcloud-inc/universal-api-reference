# <img src="https://mindcloud.imgix.net/apps/icons/id-gk-epyyg-1770742625103_1770742631169.jpeg" alt="Tinybird logo" width="28" height="28"> Tinybird: Universal API

Tinybird: Query data, manage sources, and build pipelines

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tinybird/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tinybird.co
- **Vendor API docs:** https://www.tinybird.co/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Data Sources](actions/list-data-sources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tinybird/actions/list-data-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Alter Data Source](actions/alter-data-source.md) | update |  |
| [Append Data](actions/append-data.md) | create |  |
| [Create Data Source](actions/create-data-source.md) | create |  |
| [Delete Data Source](actions/delete-data-source.md) | delete |  |
| [Get Data Source](actions/get-data-source.md) | read |  |
| [List Data Sources](actions/list-data-sources.md) | read |  |
| [Replace Data](actions/replace-data.md) | update |  |
| [Truncate Data Source](actions/truncate-data-source.md) | delete |  |

### Environment Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment Variable](actions/create-environment-variable.md) | create |  |
| [Delete Environment Variable](actions/delete-environment-variable.md) | delete |  |
| [Get Environment Variable](actions/get-environment-variable.md) | read |  |
| [List Environment Variables](actions/list-environment-variables.md) | read |  |
| [Update Environment Variable](actions/update-environment-variable.md) | update |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Ingest Events](actions/ingest-events.md) | create |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Job](actions/cancel-job.md) | update |  |
| [Delete Matching Data](actions/delete-matching-data.md) | delete |  |
| [Get Job](actions/get-job.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Data File](actions/analyze-data-file.md) | create |  |

### Pipe

| Action | Operation | Description |
| --- | --- | --- |
| [Add Pipe Node](actions/add-pipe-node.md) | create |  |
| [Create Pipe](actions/create-pipe.md) | create |  |
| [Delete Pipe](actions/delete-pipe.md) | delete |  |
| [Delete Pipe Node](actions/delete-pipe-node.md) | delete |  |
| [Get Pipe](actions/get-pipe.md) | read |  |
| [List Pipes](actions/list-pipes.md) | read |  |
| [Update Pipe](actions/update-pipe.md) | update |  |
| [Update Pipe Node](actions/update-pipe-node.md) | update |  |

### Query

| Action | Operation | Description |
| --- | --- | --- |
| [Execute SQL Query](actions/execute-sql-query.md) | read |  |
| [Execute SQL Query (GET)](actions/execute-sql-query-get.md) | read |  |
| [Query Pipe](actions/query-pipe.md) | read |  |
| [Query Pipe (POST)](actions/query-pipe-post.md) | read |  |

### Static Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Static Token](actions/create-static-token.md) | create |  |
| [Delete Static Token](actions/delete-static-token.md) | delete |  |
| [Get Static Token](actions/get-static-token.md) | read |  |
| [List Static Tokens](actions/list-static-tokens.md) | read |  |
| [Refresh Static Token](actions/refresh-static-token.md) | update |  |
| [Update Static Token](actions/update-static-token.md) | update |  |

