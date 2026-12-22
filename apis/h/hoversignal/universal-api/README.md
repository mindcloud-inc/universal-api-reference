# <img src="https://images.mindcloud.co/apps/icons/hoversignal_1776262087128.png" alt="Hoversignal logo" width="28" height="28"> Hoversignal: Universal API

Hoversignal API integration for hooks, signals, and lead access.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hoversignal/latest
- **Category:** Marketing / Advertising
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hoversignal.com
- **Vendor API docs:** https://app.hoversignal.com/docs/ui/index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test API Key Authentication](actions/test-api-key-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoversignal/actions/test-api-key-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Script Id](actions/get-site-script-id.md) | read |  |

### Easter Egg Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Easter Egg Hook](actions/create-easter-egg-hook.md) | create |  |
| [Delete Easter Egg Hook](actions/delete-easter-egg-hook.md) | delete |  |
| [List Easter Egg Hooks](actions/list-easter-egg-hooks.md) | read |  |

### Feedback Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback Hook](actions/create-feedback-hook.md) | create |  |
| [Delete Feedback Hook](actions/delete-feedback-hook.md) | delete |  |
| [List Feedback Hooks](actions/list-feedback-hooks.md) | read |  |

### Form Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Hook](actions/create-form-hook.md) | create |  |
| [Delete Form Hook](actions/delete-form-hook.md) | delete |  |
| [List Form Hooks](actions/list-form-hooks.md) | read |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [List Signal Leads](actions/list-signal-leads.md) | read |  |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [List Lottery Leads](actions/list-lottery-leads.md) | read |  |

### Lottery Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lottery Hook](actions/create-lottery-hook.md) | create |  |
| [Delete Lottery Hook](actions/delete-lottery-hook.md) | delete |  |
| [List Lottery Hooks](actions/list-lottery-hooks.md) | read |  |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Test API Key Authentication](actions/test-api-key-authentication.md) | read |  |

### Quiz Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quiz Hook](actions/create-quiz-hook.md) | create |  |
| [Delete Quiz Hook](actions/delete-quiz-hook.md) | delete |  |
| [List Quiz Hooks](actions/list-quiz-hooks.md) | read |  |

### Signal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signal](actions/create-signal.md) | create |  |
| [Delete Signal](actions/delete-signal.md) | delete |  |
| [Get Signal](actions/get-signal.md) | read |  |
| [List Signals](actions/list-signals.md) | read |  |
| [Update Signal](actions/update-signal.md) | update |  |

### Signal Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signal Hook](actions/create-signal-hook.md) | create |  |
| [Delete Signal Hook](actions/delete-signal-hook.md) | delete |  |
| [List Signal Hooks](actions/list-signal-hooks.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Spinner Hook](actions/create-spinner-hook.md) | create |  |
| [Delete Spinner Hook](actions/delete-spinner-hook.md) | delete |  |
| [List Spinner Hooks](actions/list-spinner-hooks.md) | read |  |

