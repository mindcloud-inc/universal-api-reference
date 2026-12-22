# X: Get My Profile



```
POST https://connect.mindcloud.co/v2/universal/apps/x/actions/get-my-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/x/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/x/actions/get-my-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userFields` | list<string> | no | One of: `active_follower_count`, `confirmed_email`, `connection_status`, `created_at`, `description`, `entities`, `id`, `is_identity_verified`, `location`, `name`, `org_only`, `parody`, `profile_banner_url`, `profile_image_url`, `protected`, `public_metrics`, `receives_your_chat`, `receives_your_dm`, `subscriber_count`, `subscribes_to_you`, `subscription`, `subscription_type`, `url`, `username`, `verified`, `verified_followers_count`, `verified_type`, `withheld`. Accepts multiple values in one string, delimited by `,`. |
| `expansions` | list<string> | no | One of: `affiliation`, `most_recent_post_id`, `pinned_post_id`. Accepts multiple values in one string, delimited by `,`. |
| `postFields` | list<string> | no | Fields for the posts returned by Expansions. One of: `article`, `article_title`, `attachments`, `card_uri`, `community_id`, `context_annotations`, `conversation_id`, `created_at`, `display_text_range`, `edit_controls`, `entities`, `geo`, `id`, `lang`, `matched_media_notes`, `media_metadata`, `non_public_metrics`, `note_post`, `note_request_suggestions`, `organic_metrics`, `paid_partnership`, `possibly_sensitive`, `promoted_metrics`, `public_metrics`, `reply_settings`, `scopes`, `source`, `suggested_source_links`, `suggested_source_links_with_counts`, `text`, `withheld`. Accepts multiple values in one string, delimited by `,`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native X API returns.

## Native endpoint

Through the native X API, this operation is `GET /2/users/me` (base URL `https://api.x.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-profile.md) for the provider-specific parameters and requirements.

