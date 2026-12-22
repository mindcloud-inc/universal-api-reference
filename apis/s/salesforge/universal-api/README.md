# <img src="https://images.mindcloud.co/apps/icons/icon_1774466672180.jpeg" alt="Salesforge logo" width="28" height="28"> Salesforge: Universal API

Manage outreach campaigns, mailboxes, and leads in Salesforge

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salesforge/latest
- **Category:** Marketing
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.salesforge.ai
- **Vendor API docs:** https://api.salesforge.ai/public/v2/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact](actions/get-contact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesforge/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "wks_lxxtq91neaixc8yaiqp7w",
    "contactId": "lead_n539nxku3oq5k3w1cc5py"
  }
}'
```

## Actions (36)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Contacts](actions/bulk-create-contacts.md) | create | Creates contacts in bulk in Salesforge. |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in Salesforge. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Salesforge. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Salesforge. |

### Custom Variable

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Variables](actions/list-custom-variables.md) | read | Retrieves custom variables from Salesforge. |

### Dnc

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create DNCs](actions/bulk-create-dncs.md) | create | Creates DNC entries in bulk in Salesforge. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Import Lead To Sequence](actions/import-lead-to-sequence.md) | create | Imports a lead to a sequence in Salesforge. |

### Mailbox

| Action | Operation | Description |
| --- | --- | --- |
| [List Mailboxes](actions/list-mailboxes.md) | read | Retrieves mailboxes from Salesforge. |

### Primebox Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Primebox Labels](actions/list-primebox-labels.md) | read | Retrieves Primebox labels from Salesforge. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a product in Salesforge. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Salesforge. |
| [List Products](actions/list-products.md) | read | Retrieves products from Salesforge. |

### Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sequence](actions/create-sequence.md) | create | Creates a sequence in Salesforge. |
| [Delete Sequence](actions/delete-sequence.md) | delete | Deletes a sequence from Salesforge. |
| [Get Sequence](actions/get-sequence.md) | read | Retrieves a sequence from Salesforge. |
| [List Workspace Sequences](actions/list-workspace-sequences.md) | read | Retrieves workspace sequences from Salesforge. |
| [Update Sequence](actions/update-sequence.md) | update | Updates a sequence in Salesforge. |
| [Update Sequence Status](actions/update-sequence-status.md) | update | Updates sequence status in Salesforge. |

### Sequence Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sequence Analytics](actions/get-sequence-analytics.md) | read | Retrieves sequence analytics from Salesforge. |

### Sequence Contact Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Contacts To Sequence](actions/assign-contacts-to-sequence.md) | update | Assigns contacts to a sequence in Salesforge. |

### Sequence Contact Sending Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sequence Contact Sending Data](actions/get-sequence-contact-sending-data.md) | read | Retrieves sequence contact sending data from Salesforge. |

### Sequence Contact Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Start Sequence Contact Validation](actions/start-sequence-contact-validation.md) | update | Starts sequence contact validation in Salesforge. |

### Sequence Contact Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Sequence Contact Validation Results](actions/confirm-sequence-contact-validation-results.md) | update | Confirms sequence contact validation results in Salesforge. |
| [Get Sequence Contact Validation Results](actions/get-sequence-contact-validation-results.md) | read | Retrieves sequence contact validation results from Salesforge. |
| [Skip Sequence Contact Validation Results](actions/skip-sequence-contact-validation-results.md) | update | Skips sequence contact validation results in Salesforge. |

### Sequence Contacts Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sequence Contacts Count](actions/get-sequence-contacts-count.md) | read | Retrieves a sequence contacts count from Salesforge. |

### Sequence Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Update Sequence Schedules](actions/update-sequence-schedules.md) | update | Updates sequence schedules in Salesforge. |

### Sequence Step

| Action | Operation | Description |
| --- | --- | --- |
| [Update Sequence Steps](actions/update-sequence-steps.md) | update | Updates sequence steps in Salesforge. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Threads](actions/list-workspace-threads.md) | read | Retrieves workspace threads from Salesforge. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Salesforge. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Salesforge. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Salesforge. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a workspace in Salesforge. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Salesforge. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Salesforge. |

### Workspace Sequence Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Sequence Metrics](actions/get-workspace-sequence-metrics.md) | read | Retrieves workspace sequence metrics from Salesforge. |

