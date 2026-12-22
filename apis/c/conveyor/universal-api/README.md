# <img src="https://images.mindcloud.co/apps/icons/images_1776178222020.png" alt="Conveyor logo" width="28" height="28"> Conveyor: Universal API

Manage trust centers, questionnaires, documents, and authorization workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/conveyor/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.conveyor.com
- **Vendor API docs:** https://docs.conveyor.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Connections](actions/list-connections.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conveyor/actions/list-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (27)

### Access Reviews

| Action | Operation | Description |
| --- | --- | --- |
| [Create Authorization](actions/create-authorization.md) | create | Creates an authorization in Conveyor from email or request. |
| [Create Review](actions/create-review.md) | create |  |
| [Get Authorization Request](actions/get-authorization-request.md) | read | Retrieves an authorization request from Conveyor. |
| [Ignore Authorization Request](actions/ignore-authorization-request.md) | update | Marks an authorization request as ignored in Conveyor. |
| [List Authorization Requests](actions/list-authorization-requests.md) | read | Retrieves authorization requests from Conveyor with optional filters. |
| [List Authorizations](actions/list-authorizations.md) | read | Retrieves authorizations from Conveyor with optional filters. |
| [List Open Authorization Requests](actions/list-open-authorization-requests.md) | read | Retrieves open authorization requests from Conveyor. |
| [Update Authorization](actions/update-authorization.md) | update | Updates or revokes an authorization in Conveyor. |

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Interactions](actions/list-interactions.md) | read | Retrieves interactions for a program from Conveyor. |
| [List Interactions By Connection](actions/list-interactions-by-connection.md) | read | Retrieves interactions for a connection from Conveyor. |
| [List Interactions By Document](actions/list-interactions-by-document.md) | read | Retrieves interactions for a document from Conveyor. |
| [List Interactions By Question](actions/list-interactions-by-question.md) | read | Retrieves interactions for a knowledge base question from Conveyor. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [List Connections](actions/list-connections.md) | read | Retrieves connections from Conveyor with optional filters. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a document in the Conveyor exchange. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from the Conveyor exchange. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from the Conveyor exchange. |
| [Update Document](actions/update-document.md) | update | Updates a document in the Conveyor exchange. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a folder in the Conveyor exchange. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes a folder from the Conveyor exchange. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from the Conveyor exchange. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Questionnaire](actions/create-questionnaire.md) | create | Creates a questionnaire record in Conveyor. |
| [Create Questionnaire Request](actions/create-questionnaire-request.md) | create | Creates a questionnaire request in Conveyor. |
| [List Questionnaires](actions/list-questionnaires.md) | read | Retrieves questionnaires from Conveyor with optional filters. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Access Groups](actions/list-access-groups.md) | read | Retrieves access groups for a program from Conveyor. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [List Knowledge Base Questions](actions/list-knowledge-base-questions.md) | read | Retrieves knowledge base questions from Conveyor. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Lines](actions/list-product-lines.md) | read | Retrieves product lines for a program from Conveyor. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Answer Single Question](actions/answer-single-question.md) | create | Answers a one-off question in Conveyor. |

