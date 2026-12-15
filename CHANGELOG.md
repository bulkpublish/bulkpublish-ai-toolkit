# Changelog

## 1.24.2 — 2026-12-15

- The changelog now starts at 1.19.0. Older entries are in the repository
  history.

## 1.24.1 — 2026-12-15

- `bulk-publish` and `rss-to-social` describe the large-upload and RSS steps
  through the plugin's own tools. The matching REST endpoints are listed for
  reference only.

## 1.24.0 — 2026-12-14

- `platform-reference`: `_firstComment` now posts on TikTok (accounts with
  comments and insights turned on, once the video is public, never on drafts or
  `SELF_ONLY`, up to 1,200 characters) and Discord (a message in the post's
  thread, or a reply to the post, up to 2,000 characters).

## 1.23.1 — 2026-12-12

- `check-quota`: the plan list names Agency, the plan above Business.

## 1.23.0 — 2026-12-11

- `schedule-post`: a network can have its own first comment,
  `platformSpecific.<platform>._firstComment` (wins over the top-level
  `_firstComment`; an empty string means none on that network).

## 1.22.0 — 2026-12-10

- `platform-reference`: `isAiGenerated` on Facebook (the "AI info" label on
  text, link and photo posts, Reels and video Stories; added a moment after
  publishing on text, link and photo posts), X (discloses AI-generated media on
  the first post and every thread part with media, not on a repost) and
  Pinterest (the "AI modified" label on pins, video pins and carousels). Set it
  only when the user says the content was made with AI.

## 1.21.5 — 2026-12-08

- `platform-reference`: Telegram posts render Markdown (`**bold**`,
  `*italic*`, `[anchor text](https://…)` and the rest of the syntax Discord
  reads); the caption and message limits count the visible text. It used to
  say Markdown was sent as plain text.

## 1.21.4 — 2026-12-05

- `platform-reference`: on Threads a video keeps its caption and drops
  `topicTag` when the caption's first hashtag names a different topic (one
  topic per post; the pair used to fail to publish).

## 1.21.3 — 2026-12-04

- `manage-inbox`: a reply longer than the platform allows is refused before it
  is sent, with a message naming the limit; the skill lists the limits
  (Messenger 2,000, Instagram messages 1,000 and comments 2,200, Threads 500,
  Bluesky 300 / 1,000, TikTok 150, LinkedIn 1,250, Discord 2,000).

## 1.21.2 — 2026-12-04

- `platform-reference`: Telegram takes images up to 10MB and video up to 50MB
  (it said 5MB and 20MB, the limits for a file Telegram fetches by link, which
  BulkPublish now uploads past). A larger file fails before anything is sent.

## 1.21.1 — 2026-12-03

- `content-organisation`: labels have a third `type`, `inbox`, for Inbox
  conversations (applied with `set_conversation_labels`); `create_label`
  defaults to `post`.
- `platform-reference`, `schedule-post`, `using-bulkpublish`: Threads takes the
  `thread` post type too (a per-network Threads thread).
- Antigravity plugin: `.antigravity-plugin/plugin.json` and `mcp_config.json`
  make this repository installable with
  `agy plugin install https://github.com/bulkpublish/bulkpublish-ai-toolkit`
  (hosted server at `mcp.bulkpublish.com/mcp/full` plus all skills). The
  manifest version is checked with the others.

## 1.21.0 — 2026-11-29

- `platform-reference` and `manage-channels`: Facebook Page mentions. Write
  `@[Name](facebook:page:ID)` (from `search_mentions` on a Facebook channel) for a
  real mention on Facebook and plain `@Name` everywhere else; `search_mentions`
  also finds Instagram business and creator accounts on accounts connected
  through Facebook.

## 1.20.0 — 2026-11-28

- `platform-reference`, `manage-channels`, `using-bulkpublish` and
  `video-publishing`: music on Instagram Reels (`platformSpecific.instagram.audio`,
  tracks from `get_channel_options`), only for accounts connected through
  Facebook; on any other Instagram account the Reel publishes without music.

## 1.19.4 — 2026-11-28

- `schedule-post` and `using-bulkpublish`: the X limit row also says a post to
  several X accounts uses the smallest of their limits.

## 1.19.3 — 2026-11-28

- `platform-reference`, `schedule-post` and `using-bulkpublish`: X allows
  25,000 characters for an account with a paid X subscription
  (`metadata.xSubscription` on `list_channels` is `Basic`, `Premium` or
  `PremiumPlus`) and 280 otherwise; a post to several X accounts gets the
  smallest limit. Follows a server change that is not released yet.

## 1.19.2 — 2026-11-24

- `schedule-post` and `using-bulkpublish`: a thread part can carry a poll
  (X and Threads on any part, Mastodon on the first), and in a non-thread post
  `platformThreadParts` plus a `"thread"` post type sends one network a thread
  while the others post normally.

## 1.19.1 — 2026-11-23

- `platform-reference`: an Instagram `feed_video` publishes as a Reel, so
  `trialReel` (and show-in-feed) now take effect on it too instead of being
  ignored.

## 1.19.0 — 2026-11-21

- Follows MCP server 1.60.0. The hosted `/mcp` now serves 55 tools (was 46)
  and the full server 91 (was 82). New: `add_conversation_note`,
  `set_conversation_labels`, `list_saved_replies`, `create_saved_reply`,
  `update_saved_reply` and `delete_saved_reply` (the last two on the full
  server only), `get_best_times`, `get_post_metrics_history`,
  and `get_link_analytics`. `create_schedule` and `bulk_posts`
  are now on the hosted `/mcp` too.
- `manage-inbox` covers mentions, team notes, Inbox labels and saved replies,
  and fills in a saved reply's placeholders before showing the text for
  approval.
- `get-analytics` covers best times to post (only from slots with enough
  posts), comparing a post with its account's usual, a post's figures over
  time, and link clicks; `link-tracking-review` points to `get_link_analytics`.
- Five new skills, each built only on calls checked against a running server:
  `performance-review` (posts that did better or worse than their account's
  usual, and what they share), `best-time-scheduling` (when to post, and
  scheduling into those times; falls back to the queue when there is not
  enough history), `next-week-plan` (look back over 30 days, draft, pick times,
  save as drafts until you say go), `mention-monitoring` (mentions of your
  accounts: what is covered, what is not, and confirmed public replies), and
  `saved-replies-library` (build the team's saved replies from recurring
  questions, and fill in placeholders before anything is sent).
- The Cursor plugin lists the five new skills (Cursor installs only listed
  ones), and the Gemini extension and root `plugin.json` move from 1.12.0 to
  1.19.0 with the other manifests. The manifest check now fails on a skill
  folder Cursor does not list and on any of the six versions disagreeing.
- `manage-inbox` says where a teammate's id comes from (an assignee or a note
  author), since no tool lists the team, instead of leaving the assistant to
  guess one.

## Earlier versions

The entries for 1.18.2 and earlier are in the
[repository history](https://github.com/bulkpublish/bulkpublish-ai-toolkit/commits/main).
