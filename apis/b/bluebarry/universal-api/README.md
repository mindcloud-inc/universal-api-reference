# <img src="https://images.mindcloud.co/apps/icons/bluebarry_1774972420887.png" alt="Bluebarry logo" width="28" height="28"> Bluebarry: Universal API

Build quiz funnels, landing pages, product feeds, and recommendations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bluebarry/latest
- **Category:** Commerce
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bluebarry.ai
- **Vendor API docs:** https://data.bluebarry.ai/data

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Advisors](actions/list-advisors.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/list-advisors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (41)

### Advisor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Advisor](actions/create-advisor.md) | create | Creates a new advisor in Bluebarry. |
| [Delete Advisor](actions/delete-advisor.md) | delete | Deletes an existing advisor from Bluebarry. |
| [Get Advisor](actions/get-advisor.md) | read | Retrieves a single advisor from Bluebarry. |
| [List Advisors](actions/list-advisors.md) | read | Retrieves advisor entity records from Bluebarry. |
| [Update Advisor](actions/update-advisor.md) | update | Updates an existing advisor in Bluebarry. |

### Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Advised Revenue Analytics](actions/get-advised-revenue-analytics.md) | read | Retrieves advised revenue analytics from Bluebarry. |
| [Get Average Session Duration](actions/get-average-session-duration.md) | read | Retrieves average session duration analytics from Bluebarry. |
| [Get Completion Rate](actions/get-completion-rate.md) | read | Retrieves completion rate analytics from Bluebarry. |
| [Get Conversion Rate](actions/get-conversion-rate.md) | read | Retrieves conversion rate analytics from Bluebarry. |
| [Get Engagement Rate](actions/get-engagement-rate.md) | read | Retrieves engagement rate analytics from Bluebarry. |

### Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Answer](actions/create-answer.md) | create | Creates a new answer in Bluebarry. |
| [Delete Answer](actions/delete-answer.md) | delete | Deletes an existing answer from Bluebarry. |
| [Get Answer](actions/get-answer.md) | read | Retrieves a single answer from Bluebarry. |
| [List Answers](actions/list-answers.md) | read | Retrieves answer entity records from Bluebarry. |
| [Update Answer](actions/update-answer.md) | update | Updates an existing answer in Bluebarry. |

### Landingpage

| Action | Operation | Description |
| --- | --- | --- |
| [Create Landing Page](actions/create-landing-page.md) | create | Creates a new landing page in Bluebarry. |
| [Delete Landing Page](actions/delete-landing-page.md) | delete | Deletes a landing page from Bluebarry. |
| [Get Landing Page](actions/get-landing-page.md) | read | Retrieves a landing page from Bluebarry. |
| [List Landing Pages](actions/list-landing-pages.md) | read | Retrieves landing page records from Bluebarry. |
| [Update Landing Page](actions/update-landing-page.md) | update | Updates an existing landing page in Bluebarry. |

### Liveproductfeed

| Action | Operation | Description |
| --- | --- | --- |
| [Create Live Product Feed](actions/create-live-product-feed.md) | create | Creates a new live product feed in Bluebarry. |
| [Delete Live Product Feed](actions/delete-live-product-feed.md) | delete | Deletes a live product feed from Bluebarry. |
| [Get Live Product Feed](actions/get-live-product-feed.md) | read | Retrieves a live product feed from Bluebarry. |
| [List Live Product Feeds](actions/list-live-product-feeds.md) | read | Retrieves live product feeds from Bluebarry. |
| [Update Live Product Feed](actions/update-live-product-feed.md) | update | Updates an existing live product feed in Bluebarry. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Bluebarry. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Bluebarry. |
| [Get Product](actions/get-product.md) | read | Retrieves a single product from Bluebarry. |
| [List Products](actions/list-products.md) | read | Retrieves product entity records from Bluebarry. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Bluebarry. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Create Question](actions/create-question.md) | create | Creates a new question in Bluebarry. |
| [Delete Question](actions/delete-question.md) | delete | Deletes an existing question from Bluebarry. |
| [Get Question](actions/get-question.md) | read | Retrieves a single question from Bluebarry. |
| [List Questions](actions/list-questions.md) | read | Retrieves question entity records from Bluebarry. |
| [Update Question](actions/update-question.md) | update | Updates an existing question in Bluebarry. |

### Setting

| Action | Operation | Description |
| --- | --- | --- |
| [List Settings](actions/list-settings.md) | read | Retrieves settings entity records from Bluebarry. |

### Webhooksubscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a new webhook subscription in Bluebarry. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes a webhook subscription from Bluebarry. |
| [Get Webhook Subscription](actions/get-webhook-subscription.md) | read | Retrieves a webhook subscription from Bluebarry. |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves webhook subscription records from Bluebarry. |
| [Update Webhook Subscription](actions/update-webhook-subscription.md) | update | Updates an existing webhook subscription in Bluebarry. |

