# <img src="https://images.mindcloud.co/apps/icons/images_1773437454421.png" alt="Certifier logo" width="28" height="28"> Certifier: Universal API

Create, issue, and manage digital certificates and badges

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/certifier/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://certifier.io
- **Vendor API docs:** https://developers.certifier.io/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credential](actions/get-credential.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/certifier/actions/get-credential/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (22)

### Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List Attributes](actions/list-attributes.md) | read | Retrieves all available attributes from Certifier. |

### Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credential](actions/create-credential.md) | create | Creates a new credential in Certifier. |
| [Create, Issue, and Send Credential](actions/create-issue-and-send-credential.md) | create | Creates, issues, and sends a credential in Certifier. |
| [Delete Credential](actions/delete-credential.md) | delete | Deletes an existing credential from Certifier. |
| [Get Credential](actions/get-credential.md) | read | Retrieves detailed credential information from Certifier. |
| [Issue Credential](actions/issue-credential.md) | update | Issues an existing credential in Certifier. |
| [List Credentials](actions/list-credentials.md) | read | Retrieves all available credentials from Certifier. |
| [Schedule Credential Issuance](actions/schedule-credential-issuance.md) | update | Schedules future credential issuance in Certifier. |
| [Search Credentials](actions/search-credentials.md) | read | Finds credentials in Certifier by structured search criteria. |
| [Send Credential](actions/send-credential.md) | update | Sends an existing credential from Certifier. |
| [Update Credential](actions/update-credential.md) | update | Updates an existing credential in Certifier. |

### Credential Interaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credential Interaction](actions/create-credential-interaction.md) | create | Creates a credential interaction in Certifier. |
| [List Credential Interactions](actions/list-credential-interactions.md) | read | Retrieves all credential interactions from Certifier. |

### Design

| Action | Operation | Description |
| --- | --- | --- |
| [Get Design](actions/get-design.md) | read | Retrieves detailed design information from Certifier. |
| [List Credential Designs](actions/list-credential-designs.md) | read | Retrieves all credential-specific designs from Certifier. |
| [List Designs](actions/list-designs.md) | read | Retrieves all available designs from Certifier. |

### Email Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves all email templates from Certifier. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Certifier. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Certifier. |
| [Get Group](actions/get-group.md) | read | Retrieves detailed group information from Certifier. |
| [List Groups](actions/list-groups.md) | read | Retrieves all available groups from Certifier. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Certifier. |

