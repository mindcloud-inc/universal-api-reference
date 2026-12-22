# Get My Profile with X

## Endpoint

- **Method:** `GET`
- **Path:** `/2/users/me`
- **Base URL:** `https://api.x.com`
- **Official documentation:** [Get My Profile](https://docs.x.com/x-api/users/get-my-user)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `user.fields` | query | `list<string>` | no | Accepted values: `active_follower_count`, `confirmed_email`, `connection_status`, `created_at`, `description`, `entities`, `id`, `is_identity_verified`, `location`, `name`, `org_only`, `parody`, `profile_banner_url`, `profile_image_url`, `protected`, `public_metrics`, `receives_your_chat`, `receives_your_dm`, `subscriber_count`, `subscribes_to_you`, `subscription`, `subscription_type`, `url`, `username`, `verified`, `verified_followers_count`, `verified_type`, `withheld`. Send multiple values as a string separated by `,`. |
| `expansions` | query | `list<string>` | no | Accepted values: `affiliation`, `most_recent_post_id`, `pinned_post_id`. Send multiple values as a string separated by `,`. |
| `post.fields` | query | `list<string>` | no | Fields for the posts returned by Expansions. Accepted values: `article`, `article_title`, `attachments`, `card_uri`, `community_id`, `context_annotations`, `conversation_id`, `created_at`, `display_text_range`, `edit_controls`, `entities`, `geo`, `id`, `lang`, `matched_media_notes`, `media_metadata`, `non_public_metrics`, `note_post`, `note_request_suggestions`, `organic_metrics`, `paid_partnership`, `possibly_sensitive`, `promoted_metrics`, `public_metrics`, `reply_settings`, `scopes`, `source`, `suggested_source_links`, `suggested_source_links_with_counts`, `text`, `withheld`. Send multiple values as a string separated by `,`. |
