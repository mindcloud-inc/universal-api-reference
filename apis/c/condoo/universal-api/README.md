# <img src="https://images.mindcloud.co/apps/icons/condoo_1776692521807.png" alt="condoo logo" width="28" height="28"> condoo: Universal API

Manage analytics websites, visitors, goals, and reporting

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/condoo/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trk.condoo.systems/en/
- **Vendor API docs:** https://trk.condoo.systems/en/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve User](actions/retrieve-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/condoo/actions/retrieve-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Account Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Logs](actions/list-account-logs.md) | read | Retrieves account logs from condoo. |

### Account Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Payments](actions/list-account-payments.md) | read | Retrieves account payments from condoo. |
| [Retrieve Account Payment](actions/retrieve-account-payment.md) | read | Retrieves an account payment from condoo. |

### Custom Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Domain](actions/create-custom-domain.md) | create | Creates a new custom domain in condoo. |
| [Delete Custom Domain](actions/delete-custom-domain.md) | delete | Deletes an existing custom domain from condoo. |
| [List Custom Domains](actions/list-custom-domains.md) | read | Retrieves custom domains from condoo. |
| [Retrieve Custom Domain](actions/retrieve-custom-domain.md) | read | Retrieves a custom domain from condoo. |
| [Update Custom Domain](actions/update-custom-domain.md) | update | Updates an existing custom domain in condoo. |

### Goal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Goal](actions/create-goal.md) | create | Creates a new goal in condoo. |
| [Delete Goal](actions/delete-goal.md) | delete | Deletes an existing goal from condoo. |
| [List Goals](actions/list-goals.md) | read | Retrieves goals from condoo. |
| [Retrieve Goal](actions/retrieve-goal.md) | read | Retrieves a goal from condoo. |
| [Update Goal](actions/update-goal.md) | update | Updates an existing goal in condoo. |

### Goal Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Goal Conversion](actions/create-goal-conversion.md) | create | Creates a new goal conversion in condoo. |
| [Delete Goal Conversion](actions/delete-goal-conversion.md) | delete | Deletes an existing goal conversion from condoo. |
| [List Goal Conversions](actions/list-goal-conversions.md) | read | Retrieves goal conversions from condoo. |
| [Retrieve Goal Conversion](actions/retrieve-goal-conversion.md) | read | Retrieves a goal conversion from condoo. |
| [Update Goal Conversion](actions/update-goal-conversion.md) | update | Updates an existing goal conversion in condoo. |

### Pageview

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pageview](actions/create-pageview.md) | create | Creates a new pageview in condoo. |
| [Delete Pageview](actions/delete-pageview.md) | delete | Deletes an existing pageview from condoo. |
| [List Pageviews](actions/list-pageviews.md) | read | Retrieves pageviews from condoo. |
| [Retrieve Pageview](actions/retrieve-pageview.md) | read | Retrieves a pageview from condoo. |
| [Update Pageview](actions/update-pageview.md) | update | Updates an existing pageview in condoo. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves the current user from condoo. |

### Visitor

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Visitor](actions/delete-visitor.md) | delete | Deletes an existing visitor from condoo. |
| [List Visitors](actions/list-visitors.md) | read | Retrieves visitors from condoo. |
| [Retrieve Visitor](actions/retrieve-visitor.md) | read | Retrieves a visitor from condoo. |
| [Update Visitor](actions/update-visitor.md) | update | Updates an existing visitor in condoo. |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [Create Website](actions/create-website.md) | create | Creates a new website in condoo. |
| [Delete Website](actions/delete-website.md) | delete | Deletes an existing website from condoo. |
| [List Websites](actions/list-websites.md) | read | Retrieves websites from condoo. |
| [Retrieve Website](actions/retrieve-website.md) | read | Retrieves a website from condoo. |
| [Update Website](actions/update-website.md) | update | Updates an existing website in condoo. |

### Website Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Website Statistics](actions/retrieve-website-statistics.md) | read | Retrieves website statistics from condoo. |

