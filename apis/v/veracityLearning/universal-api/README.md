# <img src="https://images.mindcloud.co/apps/icons/veracity-learning_1775824401718.png" alt="Veracity Learning logo" width="28" height="28"> Veracity Learning: Universal API

Manage xAPI statements, profiles, and activity state

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/veracityLearning/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lrs.io
- **Vendor API docs:** https://oliver.enterprise.lrs.io/docs/manual/basics/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Statements](actions/list-statements.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/list-statements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity from Veracity Learning. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Activity Profile Document](actions/delete-activity-profile-document.md) | delete | Deletes an activity profile document from Veracity Learning. |
| [Delete Agent Profile Document](actions/delete-agent-profile-document.md) | delete | Deletes an agent profile document from Veracity Learning. |
| [Delete All State Documents](actions/delete-all-state-documents.md) | delete | Deletes all state documents from Veracity Learning. |
| [Delete State Document](actions/delete-state-document.md) | delete | Deletes a state document from Veracity Learning. |
| [Get Activity Profile Document](actions/get-activity-profile-document.md) | read | Retrieves an activity profile document from Veracity Learning. |
| [Get Agent Profile Document](actions/get-agent-profile-document.md) | read | Retrieves an agent profile document from Veracity Learning. |
| [Get State Document](actions/get-state-document.md) | read | Retrieves a state document from Veracity Learning. |
| [List Activity Profile IDs](actions/list-activity-profile-ids.md) | read | Lists activity profile IDs from Veracity Learning. |
| [List Agent Profile IDs](actions/list-agent-profile-ids.md) | read | Lists agent profile IDs from Veracity Learning. |
| [List State IDs](actions/list-state-ids.md) | read | Lists state document IDs from Veracity Learning. |
| [Merge Activity Profile Document](actions/merge-activity-profile-document.md) | update | Updates an activity profile document in Veracity Learning by merging content. |
| [Merge Agent Profile Document](actions/merge-agent-profile-document.md) | update | Updates an agent profile document in Veracity Learning by merging content. |
| [Merge State Document](actions/merge-state-document.md) | update | Updates a state document in Veracity Learning by merging content. |
| [Put Activity Profile Document](actions/put-activity-profile-document.md) | update | Updates an activity profile document in Veracity Learning. |
| [Put Agent Profile Document](actions/put-agent-profile-document.md) | update | Updates an agent profile document in Veracity Learning. |
| [Put State Document](actions/put-state-document.md) | update | Updates a state document in Veracity Learning. |

### Lrsinfo

| Action | Operation | Description |
| --- | --- | --- |
| [Get LRS About](actions/get-lrs-about.md) | read | Retrieves LRS information from Veracity Learning. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent](actions/get-agent.md) | read | Retrieves a Person Object for an agent from Veracity Learning. |

### Statement

| Action | Operation | Description |
| --- | --- | --- |
| [Create Statements](actions/create-statements.md) | create | Creates one or more statements in Veracity Learning. |
| [Get More Statements](actions/get-more-statements.md) | read | Retrieves more statements from Veracity Learning. |
| [Get Statement](actions/get-statement.md) | read | Retrieves a statement from Veracity Learning by statement ID. |
| [Get Voided Statement](actions/get-voided-statement.md) | read | Retrieves a voided statement from Veracity Learning by statement ID. |
| [List Statements](actions/list-statements.md) | read | Retrieves statements from Veracity Learning. |
| [Put Statement](actions/put-statement.md) | create | Creates a single statement in Veracity Learning using a statement ID. |

