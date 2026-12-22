# <img src="https://mindcloud.imgix.net/apps/icons/jobber_1773083150934.png" alt="Jobber logo" width="28" height="28"> Jobber: Universal API

Manage clients, jobs, quotes, invoices, and field service work

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jobber/latest
- **Category:** Support / Field Service
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.getjobber.com/
- **Vendor API docs:** https://developer.getjobber.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jobber/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Visit](actions/get-visit.md) | read |  |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create |  |
| [Edit Client](actions/edit-client.md) | update |  |

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Close Job](actions/close-job.md) | update |  |
| [Create Job](actions/create-job.md) | create |  |
| [Create Job Lines](actions/create-job-lines.md) | create |  |
| [Get Job](actions/get-job.md) | read |  |
| [Get Job Lines](actions/get-job-lines.md) | read |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [List Jobs](actions/list-jobs.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Execute GraphQL](actions/execute-graphql.md) | read |  |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read |  |

### Product Or Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create |  |
| [List Items](actions/list-items.md) | read |  |
| [Update Item](actions/update-item.md) | update |  |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Property on Client](actions/create-property-on-client.md) | create |  |
| [Get Client Properties](actions/get-client-properties.md) | read |  |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [List Quotes](actions/list-quotes.md) | read |  |

