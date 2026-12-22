# <img src="https://images.mindcloud.co/apps/icons/google-slides-logo_1779812244921.png" alt="Google Slides logo" width="28" height="28"> Google Slides: Universal API

Create presentations, collaborate on slides, present live, and share recordings.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleSlides/latest
- **Category:** Content & Files / Storage
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://workspace.google.com/products/slides/
- **Vendor API docs:** https://developers.google.com/workspace/slides/api/reference/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page](actions/get-page.md) | read | Retrieves a presentation page from Google Slides. |

### Page Element

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image](actions/create-image.md) | create | Inserts an image from a public URL onto a slide. |
| [Create Shape](actions/create-shape.md) | create | Creates a shape or text box on a slide. Add text to it afterwards with Insert Text. |
| [Create Table](actions/create-table.md) | create | Creates a table on a slide. Fill cells afterwards with Insert Text and a cell location. |
| [Delete Text](actions/delete-text.md) | update | Deletes all or part of the text in a shape, text box, placeholder, or table cell. |
| [Insert Text](actions/insert-text.md) | update | Inserts text into a shape, text box, placeholder, or table cell on a slide. |

### Presentation

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Update Presentation](actions/batch-update-presentation.md) | update | Applies one or more batch update requests to a presentation in a single atomic call. Use the dedicated actions for common single changes. |
| [Copy Presentation](actions/copy-presentation.md) | create | Creates a copy of an existing presentation, optionally with a new title. |
| [Create Presentation](actions/create-presentation.md) | create | Creates a new presentation in Google Slides. |
| [Delete Presentation](actions/delete-presentation.md) | delete | Deletes an existing presentation file from Google Slides. |
| [Get Presentation](actions/get-presentation.md) | read | Retrieves a presentation from Google Slides. |
| [List Presentations](actions/list-presentations.md) | read | Lists the Google Slides presentations the connection can access, excluding trashed files. |
| [Replace All Shapes with Image](actions/replace-all-shapes-with-image.md) | update | Replaces every shape that contains a given text with an image, useful for filling image placeholders in templates. |
| [Replace All Text](actions/replace-all-text.md) | update | Replaces every occurrence of a text or pattern across the presentation, useful for filling template placeholders. |
| [Update Presentation](actions/update-presentation.md) | update | Updates an existing presentation file in Google Slides. |

### Slide

| Action | Operation | Description |
| --- | --- | --- |
| [Create Slide](actions/create-slide.md) | create | Adds a new slide to a presentation, optionally at a position and with a predefined or existing layout. |
| [Delete Object](actions/delete-object.md) | delete | Deletes a slide or page element from a presentation. |
| [Duplicate Object](actions/duplicate-object.md) | create | Duplicates a slide or page element. A duplicated slide is placed right after the original; a duplicated element stays on the same slide. |
| [Update Slides Position](actions/update-slides-position.md) | update | Moves one or more slides to a new position in the presentation. |

### Thumbnail

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Thumbnail](actions/get-page-thumbnail.md) | read | Retrieves a page thumbnail URL from Google Slides. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the profile of the Google account that authorized the connection. |

