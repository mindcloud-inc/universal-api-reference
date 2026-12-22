# <img src="https://images.mindcloud.co/apps/icons/83e3b54fdd2a62e0eb25cf68d96c579b_1773929660100.png" alt="Harness logo" width="28" height="28"> Harness: Universal API

Harness Platform integration for account, user, service account, and pipeline APIs using x-api-key authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/harness/latest
- **Category:** IT Operations / DevOps
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.harness.io/
- **Vendor API docs:** https://apidocs.harness.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Info](actions/get-current-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harness/actions/get-current-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Harness. |

### Connector

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connector](actions/create-connector.md) | create | Creates a new connector in Harness. |
| [Delete Connector](actions/delete-connector.md) | delete | Deletes a connector from Harness. |
| [List Connectors](actions/list-connectors.md) | read | Retrieves connectors from Harness. |

### Input Set

| Action | Operation | Description |
| --- | --- | --- |
| [Create Input Set](actions/create-input-set.md) | create | Creates a new input set in Harness. |
| [Delete Input Set](actions/delete-input-set.md) | delete | Deletes an input set from Harness. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pipeline](actions/create-pipeline.md) | create | Creates a new pipeline in Harness. |
| [Delete Pipeline](actions/delete-pipeline.md) | delete | Deletes a pipeline from Harness. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from Harness. |

### Pipeline Execution

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Pipeline With Input Set References](actions/execute-pipeline-with-input-set-references.md) | create | Executes a Harness pipeline with input set references. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Services](actions/list-services.md) | read | Retrieves services from Harness. |

### Service Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Accounts](actions/list-service-accounts.md) | read | Retrieves service accounts from Harness. |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Token](actions/validate-token.md) | read | Validates an access token in Harness. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Info](actions/get-current-user-info.md) | read | Retrieves the current user from Harness. |
| [List Users](actions/list-users.md) | read | Retrieves users from Harness. |

