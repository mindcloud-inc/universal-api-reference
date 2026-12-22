# <img src="https://images.mindcloud.co/apps/icons/wisewand-icon-square_1776107001920.png" alt="Wisewand logo" width="28" height="28"> Wisewand: Universal API

Wisewand is an AI SEO content platform for generating, managing, and publishing articles, product pages, category pages, discovery articles, and update posts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wisewand/latest
- **Category:** Marketing
- **Actions:** 83
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wisewand.ai
- **Vendor API docs:** https://api.wisewand.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (83)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create and run a articles](actions/create-and-run-a-articles.md) | create | Creates and runs an article in Wisewand. |
| [Create multiple articles](actions/create-multiple-articles.md) | create | Creates multiple new articles in Wisewand. |
| [Get a articles](actions/get-a-articles.md) | read | Retrieves an article from your Wisewand workspace. |
| [Get the cost of creating multiple articles](actions/get-the-cost-of-creating-multiple-articles.md) | create | Retrieves bulk article creation cost from Wisewand. |
| [Get the cost of creating one articles](actions/get-the-cost-of-creating-one-articles.md) | create | Retrieves article creation cost from Wisewand. |
| [Get the result of articles](actions/get-the-result-of-articles.md) | read | Retrieves an article result from Wisewand. |
| [List articles](actions/list-articles.md) | read | Retrieves articles from your Wisewand workspace. |
| [Run a articles](actions/run-a-articles.md) | create | Runs an article job in Wisewand. |
| [Update a articles](actions/update-a-articles.md) | update | Updates an existing article in your Wisewand workspace. |
| [Update the result of articles](actions/update-the-result-of-articles.md) | update | Updates an article result in Wisewand. |

### Author

| Action | Operation | Description |
| --- | --- | --- |
| [Get all authors](actions/get-all-authors.md) | read | Retrieves authors from your Wisewand workspace. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get all categories](actions/get-all-categories.md) | read | Retrieves categories from your Wisewand workspace. |

### Category Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create and run a categorypages](actions/create-and-run-a-categorypages.md) | create | Creates and runs a category page in Wisewand. |
| [Create multiple categorypages](actions/create-multiple-categorypages.md) | create | Creates multiple new category pages in Wisewand. |
| [Get a categorypages](actions/get-a-categorypages.md) | read | Retrieves a category page from your Wisewand workspace. |
| [Get the cost of creating multiple categorypages](actions/get-the-cost-of-creating-multiple-categorypages.md) | create | Retrieves bulk category page creation cost from Wisewand. |
| [Get the cost of creating one categorypages](actions/get-the-cost-of-creating-one-categorypages.md) | create | Retrieves category page creation cost from Wisewand. |
| [Get the result of categorypages](actions/get-the-result-of-categorypages.md) | read | Retrieves a category page result from Wisewand. |
| [List categorypages](actions/list-categorypages.md) | read | Retrieves category pages from your Wisewand workspace. |
| [Run a categorypages](actions/run-a-categorypages.md) | create | Runs a category page in Wisewand. |
| [Update a categorypages](actions/update-a-categorypages.md) | update | Updates an existing category page in your Wisewand workspace. |
| [Update the result of categorypages](actions/update-the-result-of-categorypages.md) | update | Updates a category page result in Wisewand. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Create connections](actions/create-connections.md) | create | Creates a new connection in your Wisewand workspace. |
| [Delete connections](actions/delete-connections.md) | delete | Deletes an existing connection from your Wisewand workspace. |
| [Get connections](actions/get-connections.md) | read | Retrieves a connection from your Wisewand workspace. |
| [List connections](actions/list-connections.md) | read | Retrieves connections from your Wisewand workspace. |
| [Update connections](actions/update-connections.md) | update | Updates an existing connection in your Wisewand workspace. |

### Discover Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create and run a discoverarticles](actions/create-and-run-a-discoverarticles.md) | create | Creates and runs a discovery article in Wisewand. |
| [Create multiple discoverarticles](actions/create-multiple-discoverarticles.md) | create | Creates multiple new discovery articles in Wisewand. |
| [Get a discoverarticles](actions/get-a-discoverarticles.md) | read | Retrieves a discovery article from your Wisewand workspace. |
| [Get the cost of creating multiple discoverarticles](actions/get-the-cost-of-creating-multiple-discoverarticles.md) | create | Retrieves bulk discovery article creation cost from Wisewand. |
| [Get the cost of creating one discoverarticles](actions/get-the-cost-of-creating-one-discoverarticles.md) | create | Retrieves discovery article creation cost from Wisewand. |
| [Get the result of discoverarticles](actions/get-the-result-of-discoverarticles.md) | read | Retrieves a discovery article result from Wisewand. |
| [List discoverarticles](actions/list-discoverarticles.md) | read | Retrieves discovery articles from your Wisewand workspace. |
| [Run a discoverarticles](actions/run-a-discoverarticles.md) | create | Runs a discovery article in Wisewand. |
| [Update a discoverarticles](actions/update-a-discoverarticles.md) | update | Updates an existing discovery article in your Wisewand workspace. |
| [Update the result of discoverarticles](actions/update-the-result-of-discoverarticles.md) | update | Updates a discovery article result in Wisewand. |

### Entity Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get entity counts summary](actions/get-entity-counts-summary.md) | read | Retrieves entity count summaries from your Wisewand workspace. |

### Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Create a feed](actions/create-a-feed.md) | create | Creates a new feed in your Wisewand workspace. |
| [Deletev1feedsbyid](actions/deletev1feedsbyid.md) | delete | Deletes an existing feed from your Wisewand workspace. |
| [Get a feeds](actions/get-a-feeds.md) | read | Retrieves a feed from your Wisewand workspace. |
| [List feeds](actions/list-feeds.md) | read | Retrieves feeds from your Wisewand workspace. |
| [Update a feeds](actions/update-a-feeds.md) | update | Updates an existing feed in your Wisewand workspace. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get job status](actions/get-job-status.md) | read | Retrieves a job status from your Wisewand workspace. |
| [Trigger a job](actions/trigger-a-job.md) | create | Triggers a job in your Wisewand workspace. |

### Persona

| Action | Operation | Description |
| --- | --- | --- |
| [Create personas](actions/create-personas.md) | create | Creates a new persona in your Wisewand workspace. |
| [Delete personas](actions/delete-personas.md) | delete | Deletes an existing persona from your Wisewand workspace. |
| [Get personas](actions/get-personas.md) | read | Retrieves a persona from your Wisewand workspace. |
| [List personas](actions/list-personas.md) | read | Retrieves personas from your Wisewand workspace. |
| [Update personas](actions/update-personas.md) | update | Updates an existing persona in your Wisewand workspace. |

### Product Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create and run a productpages](actions/create-and-run-a-productpages.md) | create | Creates and runs a product page in Wisewand. |
| [Create multiple productpages](actions/create-multiple-productpages.md) | create | Creates multiple new product pages in Wisewand. |
| [Get a productpages](actions/get-a-productpages.md) | read | Retrieves a product page from your Wisewand workspace. |
| [Get the cost of creating multiple productpages](actions/get-the-cost-of-creating-multiple-productpages.md) | create | Retrieves bulk product page creation cost from Wisewand. |
| [Get the cost of creating one productpages](actions/get-the-cost-of-creating-one-productpages.md) | create | Retrieves product page creation cost from Wisewand. |
| [Get the result of productpages](actions/get-the-result-of-productpages.md) | read | Retrieves a product page result from Wisewand. |
| [List productpages](actions/list-productpages.md) | read | Retrieves product pages from your Wisewand workspace. |
| [Run a productpages](actions/run-a-productpages.md) | create | Runs a product page in Wisewand. |
| [Update a productpages](actions/update-a-productpages.md) | update | Updates an existing product page in your Wisewand workspace. |
| [Update the result of productpages](actions/update-the-result-of-productpages.md) | update | Updates a product page result in Wisewand. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create projects](actions/create-projects.md) | create | Creates a new project in your Wisewand workspace. |
| [Delete projects](actions/delete-projects.md) | delete | Deletes an existing project from your Wisewand workspace. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from your Wisewand workspace. |
| [Get projects](actions/get-projects.md) | read | Retrieves a project from your Wisewand workspace. |
| [List projects](actions/list-projects.md) | read | Retrieves projects from your Wisewand workspace. |
| [Update projects](actions/update-projects.md) | update | Updates an existing project in your Wisewand workspace. |

### Publication

| Action | Operation | Description |
| --- | --- | --- |
| [Publish entity to Prestashop](actions/publish-entity-to-prestashop.md) | create | Publishes a Wisewand entity to Prestashop. |
| [Publish entity to Shopify](actions/publish-entity-to-shopify.md) | create | Publishes a Wisewand entity to Shopify. |
| [Publish entity to webhook](actions/publish-entity-to-webhook.md) | create | Publishes a Wisewand entity to a webhook. |
| [Publish entity to WooCommerce](actions/publish-entity-to-woocommerce.md) | create | Publishes a Wisewand entity to WooCommerce. |
| [Publish entity to WordPress](actions/publish-entity-to-wordpress.md) | create | Publishes a Wisewand entity to WordPress. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get daily summary of transactions](actions/get-daily-summary-of-transactions.md) | read | Retrieves daily transaction summaries from your Wisewand workspace. |
| [List transactions](actions/list-transactions.md) | read | Retrieves transactions from your Wisewand workspace. |

### Update Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create and run a updateposts](actions/create-and-run-a-updateposts.md) | create | Creates and runs an update post in Wisewand. |
| [Create multiple updateposts](actions/create-multiple-updateposts.md) | create | Creates multiple new update posts in Wisewand. |
| [Get a updateposts](actions/get-a-updateposts.md) | read | Retrieves an update post from your Wisewand workspace. |
| [Get the cost of creating multiple updateposts](actions/get-the-cost-of-creating-multiple-updateposts.md) | create | Retrieves bulk update post creation cost from Wisewand. |
| [Get the cost of creating one updateposts](actions/get-the-cost-of-creating-one-updateposts.md) | create | Retrieves update post creation cost from Wisewand. |
| [Get the result of updateposts](actions/get-the-result-of-updateposts.md) | read | Retrieves an update post result from Wisewand. |
| [List updateposts](actions/list-updateposts.md) | read | Retrieves update posts from your Wisewand workspace. |
| [Run a updateposts](actions/run-a-updateposts.md) | create | Runs an update post in Wisewand. |
| [Update a updateposts](actions/update-a-updateposts.md) | update | Updates an existing update post in your Wisewand workspace. |
| [Update the result of updateposts](actions/update-the-result-of-updateposts.md) | update | Updates an update post result in Wisewand. |

