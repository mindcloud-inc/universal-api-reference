# <img src="https://images.mindcloud.co/apps/icons/wani-kani_1775491420588.png" alt="WaniKani logo" width="28" height="28"> WaniKani: Universal API

Learn Japanese kanji, vocabulary, and track progress

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/waniKani/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.wanikani.com
- **Vendor API docs:** https://docs.api.wanikani.com/20170710/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Information](actions/get-user-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waniKani/actions/get-user-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Level Progression

| Action | Operation | Description |
| --- | --- | --- |
| [Get Level Progression](actions/get-level-progression.md) | read | Retrieves a level progression from WaniKani. |
| [List Level Progressions](actions/list-level-progressions.md) | read | Retrieves level progressions from WaniKani. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Study Material](actions/create-study-material.md) | create | Creates a new study material in WaniKani. |
| [Get Assignment](actions/get-assignment.md) | read | Retrieves an assignment from WaniKani. |
| [Get Review Statistic](actions/get-review-statistic.md) | read | Retrieves a review statistic from WaniKani. |
| [Get Study Material](actions/get-study-material.md) | read | Retrieves a study material from WaniKani. |
| [List Assignments](actions/list-assignments.md) | read | Retrieves assignments from WaniKani. |
| [List Review Statistics](actions/list-review-statistics.md) | read | Retrieves review statistics from WaniKani. |
| [List Study Materials](actions/list-study-materials.md) | read | Retrieves study materials from WaniKani. |
| [Start Assignment](actions/start-assignment.md) | update | Starts an assignment in WaniKani. |
| [Update Study Material](actions/update-study-material.md) | update | Updates an existing study material in WaniKani. |

### Reset

| Action | Operation | Description |
| --- | --- | --- |
| [List Resets](actions/list-resets.md) | read | Retrieves resets from WaniKani. |

### Spaced Repetition System

| Action | Operation | Description |
| --- | --- | --- |
| [Get Spaced Repetition System](actions/get-spaced-repetition-system.md) | read | Retrieves a spaced repetition system from WaniKani. |
| [List Spaced Repetition Systems](actions/list-spaced-repetition-systems.md) | read | Retrieves spaced repetition systems from WaniKani. |

### Subject

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subject](actions/get-subject.md) | read | Retrieves a subject from WaniKani. |
| [List Subjects](actions/list-subjects.md) | read | Retrieves subjects from WaniKani. |

### Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Summary](actions/get-summary.md) | read | Retrieves a summary from WaniKani. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Information](actions/get-user-information.md) | read | Retrieves user information from WaniKani. |
| [Update User Information](actions/update-user-information.md) | update | Updates user information in WaniKani. |

### Voice Actor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Voice Actor](actions/get-voice-actor.md) | read | Retrieves a voice actor from WaniKani. |
| [List Voice Actors](actions/list-voice-actors.md) | read | Retrieves voice actors from WaniKani. |

