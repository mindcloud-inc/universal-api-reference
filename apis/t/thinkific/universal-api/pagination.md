# Thinkific Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Thinkific expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/list-course-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "courseId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Thinkific actions that support pagination

- [List Course Reviews](actions/list-course-reviews.md)
- [List Courses](actions/list-courses.md)
- [List Enrollments](actions/list-enrollments.md)
- [List Groups](actions/list-groups.md)
- [List Instructors](actions/list-instructors.md)
- [List Orders](actions/list-orders.md)
- [List Products](actions/list-products.md)
- [List Site Scripts](actions/list-site-scripts.md)
- [List Users](actions/list-users.md)
