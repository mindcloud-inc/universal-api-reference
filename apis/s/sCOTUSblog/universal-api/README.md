# <img src="https://images.mindcloud.co/apps/icons/s-cotusblog_1776441813338.png" alt="SCOTUSblog logo" width="28" height="28"> SCOTUSblog: Universal API

Read Supreme Court news, analysis, and case coverage from SCOTUSblog

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sCOTUSblog/latest
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.scotusblog.com/
- **Vendor API docs:** https://www.scotusblog.com/rss-feeds/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Abbe R. Gluck Posts](actions/list-abbe-r-gluck-posts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sCOTUSblog/actions/list-abbe-r-gluck-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Abbe R. Gluck Posts](actions/list-abbe-r-gluck-posts.md) | read |  |
| [List Adam Feldman Posts](actions/list-adam-feldman-posts.md) | read |  |
| [List Akhil and Vikram Amar Posts](actions/list-akhil-and-vikram-amar-posts.md) | read |  |
| [List Amy Howe Posts](actions/list-amy-howe-posts.md) | read |  |
| [List Cases and Controversies Posts](actions/list-cases-and-controversies-posts.md) | read |  |
| [List Cases in the Pipeline Posts](actions/list-cases-in-the-pipeline-posts.md) | read |  |
| [List Class Actions Posts](actions/list-class-actions-posts.md) | read |  |
| [List Court Analysis Posts](actions/list-court-analysis-posts.md) | read |  |
| [List Court News Posts](actions/list-court-news-posts.md) | read |  |
| [List Craig Konnoth Posts](actions/list-craig-konnoth-posts.md) | read |  |
| [List Daniel Harawa Posts](actions/list-daniel-harawa-posts.md) | read |  |
| [List Election Litigation Posts](actions/list-election-litigation-posts.md) | read |  |
| [List Empirical SCOTUS Posts](actions/list-empirical-scotus-posts.md) | read |  |
| [List Erwin Chemerinsky Posts](actions/list-erwin-chemerinsky-posts.md) | read |  |
| [List Feed Items](actions/list-feed-items.md) | read |  |
| [List Interim Docket Blog Posts](actions/list-interim-docket-blog-posts.md) | read |  |
| [List John Elwood Posts](actions/list-john-elwood-posts.md) | read |  |
| [List Kelsey Dallas and Nora Collins Posts](actions/list-kelsey-dallas-and-nora-collins-posts.md) | read |  |
| [List Kelsey Dallas Posts](actions/list-kelsey-dallas-posts.md) | read |  |
| [List Live Blog Posts](actions/list-live-blog-posts.md) | read |  |
| [List Major Questions Posts](actions/list-major-questions-posts.md) | read |  |
| [List Merits Cases Posts](actions/list-merits-cases-posts.md) | read |  |
| [List Posts by Author](actions/list-posts-by-author.md) | read |  |
| [List Posts by Category](actions/list-posts-by-category.md) | read |  |
| [List Recurring Columns Posts](actions/list-recurring-columns-posts.md) | read |  |
| [List Ronald Mann Posts](actions/list-ronald-mann-posts.md) | read |  |
| [List Rory Little Posts](actions/list-rory-little-posts.md) | read |  |
| [List Round-up Posts](actions/list-round-up-posts.md) | read |  |
| [List SCOTUSblog Multi-author Posts](actions/list-scotusblog-multi-author-posts.md) | read |  |
| [List Term in Review Posts](actions/list-term-in-review-posts.md) | read |  |
| [List Uncategorized Posts](actions/list-uncategorized-posts.md) | read |  |
| [List View from the Court Posts](actions/list-view-from-the-court-posts.md) | read |  |
| [List What's Happening Now Posts](actions/list-whats-happening-now-posts.md) | read |  |
| [List Zachary Shemtob Posts](actions/list-zachary-shemtob-posts.md) | read |  |

