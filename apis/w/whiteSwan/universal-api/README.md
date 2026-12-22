# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-08-as-14_1775668230114.png" alt="White Swan logo" width="28" height="28"> White Swan: Universal API

White Swan is a digital insurance brokerage platform for partners. Use it to start plan requests, retrieve client and plan data, start applications, and track earnings events.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/whiteSwan/latest
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.whiteswan.io/
- **Vendor API docs:** https://docs.whiteswan.io/partner-knowledge-base/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Account Users](actions/list-account-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/list-account-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Account User

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Users](actions/list-account-users.md) | read | Retrieves account users from White Swan. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Start Application](actions/start-application.md) | create | Starts an application for a White Swan personal plan. |

### Case Party

| Action | Operation | Description |
| --- | --- | --- |
| [Add Case Party](actions/add-case-party.md) | create | Adds a case party to a White Swan case. |

### Earnings Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Earnings Events](actions/list-earnings-events.md) | read | Retrieves earnings events from White Swan. |

### Personal Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Personal Plans](actions/list-personal-plans.md) | read | Retrieves personal plans from White Swan. |

### Plan Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Plan Requests](actions/list-plan-requests.md) | read | Retrieves plan requests from White Swan. |
| [Start Personal Plan Request](actions/start-personal-plan-request.md) | create | Starts a personal plan request in White Swan. |
| [Submit Complete Plan Request](actions/submit-complete-plan-request.md) | create | Submits a complete personal plan request in White Swan. |

### Policy Search

| Action | Operation | Description |
| --- | --- | --- |
| [Policy Search](actions/policy-search.md) | read | Retrieves a White Swan policy search by ID. |

### Pre-fill Information

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pre-Fill Information](actions/create-pre-fill-information.md) | create | Creates application pre-fill information in White Swan. |

### Referred Client

| Action | Operation | Description |
| --- | --- | --- |
| [List Referred Clients](actions/list-referred-clients.md) | read | Retrieves referred clients from White Swan. |

