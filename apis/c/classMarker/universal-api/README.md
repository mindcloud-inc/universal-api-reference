# <img src="https://images.mindcloud.co/apps/icons/class-marker_1774278683514.png" alt="ClassMarker logo" width="28" height="28"> ClassMarker: Universal API

Online testing and quiz platform for retrieving exam results, managing access lists, and maintaining question banks and categories.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/classMarker/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.classmarker.com
- **Vendor API docs:** https://www.classmarker.com/online-testing/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Available Groups Links and Exams](actions/list-available-groups-links-and-exams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classMarker/actions/list-available-groups-links-and-exams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Access List

| Action | Operation | Description |
| --- | --- | --- |
| [Add Access Codes](actions/add-access-codes.md) | update |  |
| [Remove Access Codes](actions/remove-access-codes.md) | update |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create |  |
| [List Categories](actions/list-categories.md) | read |  |
| [Update Category](actions/update-category.md) | update |  |

### Exam Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Groups Links and Exams](actions/list-available-groups-links-and-exams.md) | read |  |

### Parent Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Parent Category](actions/create-parent-category.md) | create |  |
| [Update Parent Category](actions/update-parent-category.md) | update |  |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Create Question](actions/create-question.md) | create |  |
| [Get Question](actions/get-question.md) | read |  |
| [List Questions](actions/list-questions.md) | read |  |
| [Update Question](actions/update-question.md) | update |  |

### Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Recent Results for All Groups](actions/list-recent-results-for-all-groups.md) | read |  |
| [List Recent Results for All Links](actions/list-recent-results-for-all-links.md) | read |  |
| [List Recent Results for Specific Group Exam](actions/list-recent-results-for-specific-group-exam.md) | read |  |
| [List Recent Results for Specific Link Exam](actions/list-recent-results-for-specific-link-exam.md) | read |  |

