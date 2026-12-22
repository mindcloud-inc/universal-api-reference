# <img src="https://images.mindcloud.co/apps/icons/middesk-icon-96_1776353536433.png" alt="Middesk logo" width="28" height="28"> Middesk: Universal API

Middesk provides business verification, entity management, onboarding, monitoring, agents, webhooks, documents, and related KYB workflows through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/middesk/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 68
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.middesk.com
- **Vendor API docs:** https://docs.middesk.com/build/api-keys

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get TIN Match Availability](actions/get-tin-match-availability.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-tin-match-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (68)

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create an action on an object](actions/create-action.md) | create | Creates an action on an object in Middesk. |
| [Retrieve an action](actions/get-action.md) | read | Retrieves an action from your Middesk account. |
| [List actions for an object](actions/list-actions.md) | read | Retrieves actions for an object from Middesk. |

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve an agent](actions/get-agent.md) | read | Retrieves an agent from your Middesk account. |
| [List agents](actions/list-agents.md) | read | Retrieves agents from your Middesk account. |

### Agent Run

| Action | Operation | Description |
| --- | --- | --- |
| [Create an agent run](actions/create-agent-run.md) | create | Creates an agent run in Middesk. |
| [Retrieve an agent run](actions/get-agent-run.md) | read | Retrieves an agent run from Middesk. |
| [List agent runs](actions/list-agent-runs.md) | read | Retrieves agent runs from your Middesk account. |

### Agent Run Event Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Stream agent run events](actions/stream-agent-run-events.md) | read | Retrieves streamed events for a Middesk agent run. |

### Agent Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Create an agent thread](actions/create-agent-thread.md) | create | Creates an agent thread in Middesk. |
| [Retrieve an agent thread](actions/get-agent-thread.md) | read | Retrieves an agent thread from Middesk. |
| [List agent threads](actions/list-agent-threads.md) | read | Retrieves agent threads from your Middesk account. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create an application](actions/create-application.md) | create | Creates an application in your Middesk account. |

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [Create a business](actions/create-business.md) | create | Creates a business in your Middesk account. |
| [Retrieve a business](actions/get-business.md) | read | Retrieves a business from your Middesk account. |
| [List Businesses](actions/list-businesses.md) | read | Retrieves businesses from your Middesk account. |
| [Update a business](actions/update-business.md) | update | Updates a business in your Middesk account. |

### Business Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create a business batch](actions/create-business-batch.md) | create | Creates a business batch in Middesk. |
| [Retrieve a business batch](actions/get-business-batch.md) | read | Retrieves a business batch from Middesk. |
| [List business batches](actions/list-business-batches.md) | read | Retrieves business batches from your Middesk account. |

### Business Batch Csv

| Action | Operation | Description |
| --- | --- | --- |
| [Download business batch CSV](actions/get-business-batch-csv.md) | read | Retrieves a business batch CSV from Middesk. |

### Business Document

| Action | Operation | Description |
| --- | --- | --- |
| [List documents for a business](actions/list-documents.md) | read | Retrieves business documents from your Middesk account. |

### Business Identity Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete business identities](actions/autocomplete-business-identities.md) | create | Autocompletes business identities in your Middesk account. |

### Business Lien

| Action | Operation | Description |
| --- | --- | --- |
| [Create a lien for a business](actions/create-lien.md) | create | Creates a lien for a business in Middesk. |
| [List liens for a business](actions/list-liens.md) | read | Retrieves liens for a business in Middesk. |

### Business Lien Filing Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create lien filings in batch](actions/create-lien-filings-in-batch.md) | create | Creates lien filings in batch in Middesk. |

### Business Monitor

| Action | Operation | Description |
| --- | --- | --- |
| [Create a monitor for a business](actions/create-business-monitor.md) | create | Creates a business monitor in Middesk. |
| [Delete a monitor for a business](actions/delete-business-monitor.md) | delete | Deletes a business monitor from Middesk. |
| [Retrieve a monitor for a business](actions/get-business-monitor.md) | read | Retrieves a business monitor from Middesk. |
| [Update a monitor for a business](actions/update-business-monitor.md) | update | Updates a business monitor in Middesk. |

### Business Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create an order for a business](actions/create-order.md) | create | Creates an order for a business in Middesk. |
| [Retrieve an order](actions/get-order.md) | read | Retrieves an order from your Middesk account. |

### Business Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List orders for a business](actions/list-orders.md) | read | Retrieves orders for a business in Middesk. |

### Business Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve a business PDF](actions/get-business-pdf.md) | read | Retrieves a business PDF from Middesk. |

### Business Policy Result

| Action | Operation | Description |
| --- | --- | --- |
| [List policy results for a business](actions/list-business-policy-results.md) | read | Retrieves policy results for a business in Middesk. |

### Business Prefill

| Action | Operation | Description |
| --- | --- | --- |
| [Prefill business information](actions/business.md) | create | Prefills business information in your Middesk account. |

### Business Review

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve a review for a business](actions/get-business-review.md) | read | Retrieves a business review from Middesk. |

### Business Timeline

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve timeline for a business](actions/get-business-timeline.md) | read | Retrieves a business timeline from Middesk. |

### Business Website Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve website analysis for a business](actions/get-business-website.md) | read | Retrieves website analysis for a business in Middesk. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create a company](actions/create-company.md) | create | Creates a company in your Middesk account. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get a document](actions/get-document.md) | read | Retrieves a document from your Middesk account. |

### Document Download Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get document download URL](actions/get-document-download-url.md) | read | Retrieves a document download URL from Middesk. |

### Information Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Information Requests](actions/list-information-requests.md) | read | Retrieves information requests from your Middesk account. |

### Jurisdiction

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch supported local jurisdictions](actions/list-jurisdictions.md) | read | Retrieves supported local jurisdictions from Middesk. |

### Lien Termination

| Action | Operation | Description |
| --- | --- | --- |
| [Create a termination for a lien](actions/create-lien-termination.md) | create | Creates a lien termination in Middesk. |

### Mail Item

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve a mail item](actions/get-mail-item.md) | read | Retrieves a mail item from Middesk. |
| [List mail items](actions/list-mail-items.md) | read | Retrieves mail items from your Middesk account. |
| [Update a mail item](actions/update-mail-item.md) | update | Updates a mail item in Middesk. |

### Monitor Bulk Disable

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk disable monitors](actions/bulk-disable-monitors.md) | create | Disables business monitors in bulk in Middesk. |

### Oidc Public Key

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve OIDC public keys](actions/get-oidc-keys.md) | read | Retrieves OIDC public keys from Middesk. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve an order by ID](actions/get-order-by-id.md) | read | Retrieves an order from Middesk by ID. |
| [Update an order](actions/update-order.md) | update | Updates an order in your Middesk account. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [List questions](actions/list-questions.md) | read | Retrieves agent questions from your Middesk account. |

### Registration Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create a registration request](actions/create-registration-request.md) | create | Creates a registration request in Middesk. |
| [Delete a registration request](actions/delete-registration-request.md) | delete | Deletes a registration request from Middesk. |
| [Retrieve a registration request](actions/get-registration-request.md) | read | Retrieves a registration request from Middesk. |
| [List registration requests](actions/list-registration-requests.md) | read | Retrieves registration requests from your Middesk account. |

### Registration Request Guest Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch guest dashboard link for a registration request](actions/get-registration-request-guest-dashboard.md) | read | Retrieves a guest dashboard link from Middesk. |

### Related Business

| Action | Operation | Description |
| --- | --- | --- |
| [List related businesses](actions/list-related-businesses.md) | read | Retrieves related businesses from your Middesk account. |

### Signal

| Action | Operation | Description |
| --- | --- | --- |
| [Create a signal](actions/create-signal.md) | create | Creates a signal in your Middesk account. |
| [Retrieve a signal](actions/get-signal.md) | read | Retrieves a signal from your Middesk account. |
| [List signals](actions/list-signals.md) | read | Retrieves signals from your Middesk account. |

### Tin Match Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get TIN Match Availability](actions/get-tin-match-availability.md) | read | Retrieves TIN match availability from Middesk. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create a webhook](actions/create-webhook.md) | create | Creates a webhook in your Middesk account. |
| [Delete a webhook](actions/delete-webhook.md) | delete | Deletes a webhook from your Middesk account. |
| [Retrieve a webhook](actions/get-webhook.md) | read | Retrieves a webhook from your Middesk account. |
| [List webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your Middesk account. |
| [Update a webhook](actions/update-webhook.md) | update | Updates a webhook in your Middesk account. |

