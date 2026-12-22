# <img src="https://images.mindcloud.co/apps/icons/id-y6r-rbbnx-logos_1774285006734.png" alt="Sertifier logo" width="28" height="28"> Sertifier: Universal API

Issue, automate, and track digital certificates and badges

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sertifier/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sertifier.com
- **Vendor API docs:** https://sertifier.docs.apiary.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Authentication](actions/test-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sertifier/actions/test-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Add Attribute](actions/add-attribute.md) | create | Creates a new attribute in Sertifier. |
| [List Attributes](actions/list-attributes.md) | read | Finds attributes in Sertifier by search filters. |
| [Update Attribute](actions/update-attribute.md) | update | Updates an existing attribute in Sertifier. |

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Test Authentication](actions/test-authentication.md) | read | Tests the current authentication setup for Sertifier. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Add Campaign](actions/add-campaign.md) | create | Creates a new campaign in Sertifier. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from Sertifier. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from a Sertifier workspace. |
| [List Campaigns](actions/list-campaigns.md) | read | Finds campaigns in Sertifier by search filters. |
| [Schedule Campaign](actions/schedule-campaign.md) | update | Schedules an existing campaign in Sertifier. |
| [Send Campaign](actions/send-campaign.md) | update | Sends an existing campaign in Sertifier. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Sertifier. |

### Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Add Credentials To Campaign](actions/add-credentials-to-campaign.md) | create | Adds credentials to a Sertifier campaign. |
| [Delete Credential](actions/delete-credential.md) | delete | Deletes an existing credential from Sertifier. |
| [Generate Credential PDF Link](actions/generate-credential-pdf-link.md) | read | Retrieves a credential PDF link from Sertifier. |
| [Get Credential](actions/get-credential.md) | read | Retrieves a credential from a Sertifier workspace. |
| [List Credentials](actions/list-credentials.md) | read | Finds credentials in Sertifier by search filters. |
| [Publish Credential](actions/publish-credential.md) | update | Publishes an existing credential in Sertifier. |
| [Update Credential](actions/update-credential.md) | update | Updates an existing credential in Sertifier. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Add Recipient](actions/add-recipient.md) | create | Creates a new recipient in Sertifier. |
| [Delete Recipient](actions/delete-recipient.md) | delete | Deletes an existing recipient from Sertifier. |
| [List Recipients](actions/list-recipients.md) | read | Finds recipients in Sertifier by search filters. |
| [Update Recipient](actions/update-recipient.md) | update | Updates an existing recipient in Sertifier. |

### Skill

| Action | Operation | Description |
| --- | --- | --- |
| [List Skills](actions/list-skills.md) | read | Finds skills in Sertifier by search filters. |

