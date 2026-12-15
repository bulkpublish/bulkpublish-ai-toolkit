# Changelog

## 1.24.1 — 2026-12-15

- `bulk-publish` and `rss-to-social` describe the large-upload and RSS steps
  through the plugin's own tools. The matching REST endpoints are listed for
  reference only.
- Older changelog entries describe sign-in in words only.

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

## 1.18.2 — 2026-11-20

- The repository now holds only Markdown, JSON, YAML and PNG files, as the
  Claude plugin directory requires of a community plugin. The manifest check
  that ran as a script now runs inside the CI workflow itself, and the Cursor
  logo is the PNG.
- Older changelog entries describe sign-in in words.

## 1.18.1 — 2026-11-20

- **Every setup in the README now uses the hosted server with sign-in.**
  Nothing is installed and nothing is read from your machine. The examples
  that started a local package are gone; to run the server on your own machine,
  follow the instructions on the `@bulkpublish/mcp-server` npm page. Claude
  Desktop now adds BulkPublish as a custom connector.
- Install commands for the SDKs and the CLI are replaced with links to their
  own pages, and Agent Skills point to your agent's own skills installer.
- The tool reference marks the 46 tools the hosted `/mcp` now serves, and
  the Cursor setup says plainly that you sign in once on the BulkPublish
  page.
- `manage-inbox` names the plans that include a feature instead of suggesting
  an upgrade, and `manage-channels` matches the shared skill source again.
- `using-bulkpublish` describes the direct-upload step in words instead of a
  shell command, and every server address in the README is the plain hosted
  URL. The hosted setups all sign in through the browser.
- The repository's own checks no longer download anything: the step that
  fetched Cursor's schemas and installed a validator is gone; the local
  manifest, path and version checks remain.

## 1.18.0 — 2026-11-19

- **Two more analytics tools.** `get_account_analytics` (daily followers,
  impressions, reach and profile views per channel) and
  `get_engagement_analytics` (engagement across posts, per platform and per
  day, with a top-posts ranking). The local server and `/mcp/full` serve 82.
- **Instagram carousels take 2 to 20 items**, images, videos or a mix.
  `platform-reference` and `bulk-publish` say so.
- **An AI info label for Instagram and Threads.** `platform-reference` lists
  `isAiGenerated`, to be set only when the user says the content was made
  with AI.
- `video-publishing` and `platform-reference` note that TikTok may show its
  own default description on a video sent to drafts.

## 1.17.1 — 2026-11-16

- **Repeat schedules choose media per platform.** `recurring-posts` lists
  `platformMediaFileIds`: which of the schedule's files each platform gets on
  every run. A platform that is not listed gets all of them.
- **Templates cannot start as a thread.** `content-organisation` says a
  template's `postFormat` is never `thread`, and that empty text is only
  allowed when the setup holds something.

## 1.17.0 — 2026-11-16

- **Per-platform media.** `schedule-post` and `manage-scheduled-posts` describe
  `platformMediaFileIds`: attach every file, then say which ones each platform
  publishes, e.g. `{"x": [12], "linkedin": []}`. A platform that is not listed
  gets all of them; an empty list posts it without media.
- **Templates can keep a post setup.** `content-organisation` no longer says
  templates are text only: a caption template can also keep channels, format,
  post types, media and per-platform media and text, and lists its files in
  `media`. Starting a post from one passes that setup on to `create_post`.

## 1.16.4 — 2026-11-13

- **Snapchat sticker options.** The platform reference now says sticker text and
  position are ignored without a `link`, rather than that they need one.

## 1.16.3 — 2026-11-13

- **X takes up to 20 images per post.** The platform reference now lists 0-20 images
  for an X `tweet` (and each thread part), up from 4. Up to 4 show as a grid on X;
  5 or more scroll sideways. One video and no mixing are unchanged.

## 1.16.2 — 2026-11-09

- **Snapchat options in the platform reference.** Story and Spotlight posts can carry
  a link sticker (`link`, `linkStickerText`, `linkStickerPosition`) and on-screen text
  (`overlayText`, `overlayPosition`), and a Story can stay up 1, 2, 3 or 7 days
  (`storyDurationDays`). `saveToProfile` is marked as having no effect.

## 1.16.1 — 2026-11-05

- **Auto-connect for organizations.** The hosted server now supports
  enterprise-managed authorization: on Claude Team and Enterprise, a
  BulkPublish workspace owner can trust the organization's issuer and members
  are connected without signing in. The README's hosted-server
  section and the `using-bulkpublish` skill say so, including what to check when
  one person is still asked to sign in.

## 1.16.0 — 2026-11-03

- **33 skills, up from 8.** The plugin now ships every skill the BulkPublish
  connectors use, from one source shared with the ChatGPT plugin, so the two
  can no longer disagree. New: `fix-failed-posts`, `manage-scheduled-posts`,
  `post-approvals`, `video-publishing`, `recurring-posts`,
  `content-organisation`, `client-review-and-connect` and `rss-to-social`,
  plus 17 skills for planning, writing, adapting, reviewing and reporting on
  content. The list is in `skills/README.md`.
- **Corrected:** deleting a post is described as it works. Any post can be
  deleted except one publishing right now; a published post stays live on the
  platforms, and deleting a post made by a repeat schedule switches that
  schedule off. The skills used to say only drafts and failed posts could be
  deleted.
- **Corrected:** TikTok photo slideshows (1 to 35 images with
  `postTypeOverrides.tiktok: "photo_slideshow"`) are described everywhere; a
  TikTok post is no longer said to need a video. The post-type tables are now
  read from the server's own schema, so X, Facebook, LinkedIn, Threads and
  Bluesky list every type they take (several were missing). Threads chains are
  made with `postFormat: "thread"`, not a post type.
- **Corrected:** `check-quota` no longer carries a table of plan limits, which
  had fallen behind (Free is now 1 post a day, and Lifetime was missing). It
  reads the live figures from `get_quota_usage`.
- **Corrected:** RSS feeds are checked every 60, 60, 30 or 15 minutes on Free,
  Lifetime, Pro and Business, and capped at 1, 3, 10 and 50 feeds.
- Cursor (`mcp.json`) and the Gemini CLI extension now connect to
  `https://mcp.bulkpublish.com/mcp/full`, like the Claude Code plugin, because
  the skills they ship are written for the full tool set.
- The skill files are generated: edit them in `bulkpublish-api/skills/src`.

## 1.15.0 — 2026-10-29

- Docs follow MCP server 1.49.0: the hosted server now serves 26 tools (32 with
  the Inbox), adding labels, approvals, channel options, post comments and
  `update_channel`; the local server serves 80.
- The `using-bulkpublish` skill explains that `update_post` `channels` is the
  full list, so dropping a channel from a scheduled post means sending every
  other channel.
  A channel the post has already gone out on cannot be dropped.

## 1.14.1 — 2026-10-24

- Claude plugin listing: privacy policy, terms and support links set in
  `.claude-plugin/plugin.json`, as the plugin directory asked.
- The `using-bulkpublish` skill no longer describes running the server locally;
  plugin users connect to the hosted server, and local setup stays in the README.

## 1.14.0 — 2026-10-24

- The Claude Code plugin now connects to the hosted server at
  `https://mcp.bulkpublish.com/mcp/full` instead of starting the npm package
  on your machine. Nothing runs on your machine. Sign in once from `/mcp`
  (bulkpublish → Authenticate) on the BulkPublish page; nothing is entered at
  install time. Every tool the local server had is
  still there, plus the ones added since 1.33.2. `.mcp.json` points at the same
  address.
- Uploading a local file by path (`upload_media` with `filePath`) is not
  possible on a hosted server. The skills now describe the direct upload
  (`create_media_upload`, a PUT from your machine, `finalize_media_upload`).
  Files at a public URL still go through `upload_media`.
- If you also added the local server by hand with `claude mcp add`, remove it
  so the tools are not listed twice.
- Local setup examples now use `@bulkpublish/mcp-server@1.48.2`. Earlier
  versions did not start when run locally.

## 1.13.0 — 2026-10-09

- `platform-reference` lists the new post options for X, Bluesky, Mastodon,
  Threads, Instagram, Facebook, TikTok, YouTube, Pinterest, LinkedIn, Telegram,
  Discord and Tumblr, the LinkedIn post types `document`, `poll` and `reshare`,
  and that documents (PDF, Word, PowerPoint) publish to LinkedIn only.
- Telegram now takes options (it used to be listed as having none).
- `manage-inbox` notes that Threads supports hide and unhide, Facebook supports
  hide, unhide and delete, and hidden comments come back with `hidden: true`.

## 1.12.0 — 2026-10-09

### Removed

- Reddit platform support. Breaking: `reddit` is no longer a valid platform
  value; the Reddit section of `platform-reference` and its rows in
  `manage-channels` and `get-analytics` are gone.

## 1.11.0 — 2026-10-05

- New `manage-inbox` skill: read and triage Inbox conversations (DMs,
  reviews, comment threads), reply to DMs and comments, and moderate
  comments. The assistant shows the exact text and recipient and asks before
  every send, reply or deletion, and never sends in bulk.
- Tool counts: seven new Inbox and comment tools. The local server serves 79
  (was 72); the hosted server serves them in its 27-tool `inbox` profile, and
  stays at 20 under `core`.
- `using-bulkpublish` and README list the new tools and explain which are
  plan-gated (the Inbox is Pro and Business) and when a channel needs
  reconnecting.
- Cursor plugin registers `manage-inbox`.

## 1.10.9 — 2026-10-02

- Skills: `search_mentions` now covers Mastodon. Handles come back as
  `@username` (same server) or `@username@domain` (another server).

## 1.10.8 — 2026-09-27

- Skills: Bluesky video no longer claims a 100MB limit (not published for
  the upload path used; ~19MB proven). Pinterest video pins are 4 seconds to
  5 minutes, with no published file size for ordinary pins (2GB is the
  video-ads figure).

## 1.10.7 — 2026-09-27

- Skills: X video length is back to 140 seconds (up to 4 hours with X
  Premium), per X's own help center. 1.10.6 had moved it to 20 minutes from
  X's API upload docs, which is not what a standard account may post.

## 1.10.6 — 2026-09-27

- Skills: media specs corrected against each platform's own docs. X videos
  run to 20 minutes (longer on X Premium), not 140 seconds; Bluesky and
  Mastodon set no video length; Instagram Reels are 3 seconds to 15 minutes,
  not 3–90 seconds; TikTok allows 3 minutes for every account and 5 or 10 for
  some. Added the Reel and Story ranges for Facebook and Instagram, the Threads
  5-minute cap and the Pinterest 4-second floor, all of which BulkPublish now
  checks when a post is scheduled or published.

## 1.10.5 — 2026-09-27

- README: a Grok Bot section. Like Muse, it is set up with one chat message
  and an Authorize card.

## 1.10.4 — 2026-09-26

- README: a Muse section. Muse has no connector settings screen, so setup is one
  chat message with the hosted server address.

## 1.10.3 — 2026-09-26

- Plugin: the MCP server version is pinned to 1.33.2 instead of the unpinned
  latest, as the Claude plugin directory requires.

## 1.10.2 — 2026-09-26

- README: the local server has 72 tools, not 51.
- `platform-reference`: TikTok `privacyLevel` values are `PUBLIC_TO_EVERYONE`,
  `MUTUAL_FOLLOW_FRIENDS`, `FOLLOWER_OF_CREATOR`, `SELF_ONLY` (others are rejected),
  and an omitted value publishes as `PUBLIC_TO_EVERYONE`, not `SELF_ONLY`. Reddit
  video `thumbnailUrl` is optional: the video's poster frame is used when omitted.
- `schedule-post`: TikTok post type is `photo_slideshow`, not `slideshow`. RSS feed
  limits and check interval depend on the plan (not a flat 20 feeds / 15 minutes),
  and `mode: "publish"` returns 403 `FEATURE_DISABLED` on plans without auto-publish.
- `get-analytics`: `get_analytics` takes `from` / `to`, not `startDate` / `endDate`.
- `using-bulkpublish`: `compare` works only for windows of 15 days or fewer.
- `manage-channels`: `tokenStatus` is `valid` / `expiring_soon` / `expired`;
  `search_mentions` also covers LinkedIn; channel sets have MCP tools.
- `bulk-publish`: multipart uploads have MCP tools. Storage quota on a multipart
  upload is 403 `QUOTA_EXCEEDED`, not 429. Bulk `reschedule` can return 403
  `QUOTA_EXCEEDED` (pending-scheduled or per-day cap) and 400 on a bad date.
- `schedule-post`: `content` is optional (media-only posts). `get_queue_slot`
  returns `{scheduledAt, dayLabel}`, not `{suggestedTime, timezone}`. Over the
  RSS feed limit is 403 `QUOTA_EXCEEDED`. A scheduled post naming a disconnected
  channel is 400 `CHANNEL_INACTIVE`.

## 1.10.1 — 2026-09-24

- Documents the optional `ifUnmodifiedSince` on `approve_post` / `reject_post`: pass
  the `updatedAt` of the version shown to the user, and a post that changed since is
  left untouched with a 409.
- Corrects the 409 wording: the post changed since you loaded it, or is no longer
  awaiting approval. A moved scheduled time is not a cause. Approve and reject both
  set `publishWhenApproved` to `false`.

## 1.10.0 — 2026-09-24

- Documents `publishWhenApproved` on `create_post` / `update_post`: a post approved
  after its scheduled time publishes straight away instead of returning to draft.
  `schedule-post` adds a "Publish now, with review" flow (schedule for the current
  time + `requestApproval` + `publishWhenApproved`) and says not to set it when the
  user chose a specific time.
- Documents the optional `whenLate` (`"publish"` | `"hold"`) on `approve_post`, which
  decides what a late approval does; left out, the post's `publishWhenApproved` decides.

## 1.9.7 — 2026-09-24

- `schedule-post` and `bulk-publish` say pending and rejected posts "do not publish"
  until approved, instead of describing how that is done.
- The approve/reject **409** now names every cause: someone else approved, rejected or
  withdrew the post, or (on approve) its scheduled time moved.
- `schedule-post` and the README say `requestApproval` applies only to scheduled posts;
  a draft ignores it and stays `approvalStatus: "none"`.

## 1.9.6 — 2026-09-23

- `schedule-post` and the README describe the new approval rule: approving a pending
  post publishes it at its scheduled time, or immediately if that time passed less than
  15 minutes ago. If it passed more than 15 minutes ago, the post is approved but not
  published — it comes back with `status: "draft"` (`approvalStatus: "approved"`,
  `scheduledAt` unchanged) and the author is notified to choose a new time. Agents
  should read the returned `status` instead of saying the post went out.
- `approve_post` / `reject_post` document the **409** returned when the post stopped
  awaiting approval while the request was in flight (approved, rejected or withdrawn by
  someone else): reload it with `get_post` and review again.

## 1.9.5 — 2026-09-17

- `check-quota` documents the fourth `plan` value, `ltd`: the Lifetime plan granted by
  an AppSumo license. Treat it as Free-like for X (no included budget, credits only)
  and otherwise read `limits` rather than assuming figures from the plan name.

## 1.9.4 — 2026-09-13

- The RSS field-mapping reference now covers `articleImage` (`when_needed` default /
  `always` / `never`): a feed item with no picture of its own borrows one from the
  article it links to, so a text-only feed works on Instagram, Pinterest and Snapchat
  instead of skipping those channels. Also corrects the old claim that image-required
  platforms are skipped whenever an item lacks an enclosure — that now happens only
  when the article yields nothing too.

## 1.9.3 — 2026-09-11

- Cursor plugin no longer lists the `check-quota` skill: it connects to the
  hosted server, whose 20-tool profile has no quota tools, so the skill promised
  something that server cannot do. The Claude Code plugin keeps it (its local
  server has them).

- `plugin.json` now passes `claude plugin validate --strict`: the MCP server
  reference is plugin-root relative (`./.mcp.json`).
- README gains a Privacy Policy section, as the Connectors Directory requires
  for locally run connectors.
- The platform reference says 15 platforms, matching every other surface
  (Reddit is documented but marked switched off).

## 1.9.2 (2026-09-11)

### Fixed
- `schedule-post`: a `scheduledAt` that is now or in the past is accepted and publishes immediately (it was described as required to be in the future), so agents no longer refuse it, and are told to double-check the date.

- **1.9.1 broke the GitHub import it claimed to fix.** Cursor's Import from
  GitHub Repo imports a repository *as a marketplace* and reads
  `.cursor-plugin/marketplace.json`; the import had been working, and removing
  that file is what stopped it. The single-entry `marketplace.json` with
  `source: "./"` beside `plugin.json` is the intended shape for a
  single-plugin repo, and is what other listed single-plugin repos ship.
  Restored. The validator accepts the pairing again and says why, so it is not
  removed a third time.
- Note on re-importing: pasting an already-imported repo does nothing visible
  because it is already registered. Use the marketplace's refresh button, or
  wait for auto-refresh, which re-indexes at most once every ten minutes.

## 1.9.1 (2026-09-11)

### Fixed

- **The repo declared itself both a plugin and a marketplace, and Cursor
  imported neither.** `.cursor-plugin/` held a `plugin.json` *and* a
  `marketplace.json` whose only entry pointed back at the repo root with
  `source: "./"`. Cursor recognises two shapes and never mixes them: a
  single-plugin repo has `plugin.json` at the root, a marketplace has
  `marketplace.json` at the root and each plugin in its own subdirectory —
  their own marketplace root holds `marketplace.json` alone, and not one of
  the 70 plugins in it uses `source: "./"`. Pasting the repo URL into Import
  from GitHub Repo did nothing at all, with no error. This is a single-plugin
  repo, so `marketplace.json` is gone.
- **The validator now understands both shapes** and fails on the hybrid, with
  the reason spelled out, so the same silent failure cannot return. CI checks
  `marketplace.json` against its schema only when one exists.

## 1.9.0 (2026-09-11)

### Added

- **Cursor plugin.** `.cursor-plugin/plugin.json` sits alongside the Claude
  manifests over the same `skills/` tree, so one repo serves both marketplaces
  and neither copy of the skills can drift from the other. The plugin points at the hosted server
  at `https://mcp.bulkpublish.com/mcp`, which authorizes over OAuth 2.1 with
  Dynamic Client Registration and PKCE, so there is nothing to configure. All seven skills ship with it.
- **Logo.** The plated mark, referenced by relative path from both Cursor
  manifests so it resolves as the marketplace logotype.
- **A CI job** that runs on every push and pull request, checks both manifests against Cursor's published
  schemas, and fails on a version mismatch between the Claude and Cursor
  manifests. An earlier Cursor plugin lived in another repo and was deleted by
  an unrelated commit that moved the skills directory out from under it; this
  job exists so that cannot happen again unnoticed.

### Fixed

- **The plugin manifests claimed 1.6.4 while this changelog was at 1.8.0.**
  Both are now 1.9.0, and CI fails if they diverge.

## 1.8.0 (2026-09-10)

### Added

- **`using-bulkpublish` skill.** One standalone reference covering the tool
  surface, the shape of a post, every network's character limit and post
  types, the status vocabulary including `partial` and `processing`, plan
  limits, the field-name mistakes that produce a 400, and four worked
  recipes. Written to be readable on its own, with no links, so it can be
  used as a directory listing as well as a skill.

### Fixed

- **`check-quota` published stale free-plan figures.** It claimed 5 posts a
  day, 50 a month, 500MB of storage, 100 API requests a day, 5 labels and 1
  repeating schedule. The real numbers are 3, 30, 100MB, 30, 10 and 0. The
  Pro and Business channel counts were wrong too (15/55, actually 30/75).
  Regenerated from the plan table, and extended with the per-network account
  cap, team seats and RSS rows it never had.

## 1.7.0 (2026-09-10)

### Added

- **Starter prompts.** Eight prompts to paste once the server is connected,
  covering the first things people actually do: audit what is connected,
  draft and queue one post, turn a link into per-network posts, plan a week,
  post an image with caption options, review the next fortnight, retry what
  failed, and read the analytics back. Each uses only the hosted `core`
  profile, so nothing here asks the assistant for a tool it cannot reach.
- **Hosted-server setup for every client.** Each section was stdio-only, so
  the recommended route (OAuth sign-in in the browser) was documented
  only in the general Hosted server section. Every client now shows both.
- **Antigravity, Cline, Warp and Grok sections.** Their config shapes are the
  ones most likely to be guessed wrong: Antigravity accepts only `serverUrl`
  and rejects `url`/`httpUrl`, Cline wants `type: "streamableHttp"`, and
  Warp's dialog takes the server object with no `mcpServers` wrapper.

### Fixed

- **The tool list said 51 under a heading saying 51, beside a table saying
  72.** It was missing hashtag groups, templates, calendar notes, review
  links, client connect links, `share_post`/`unshare_post` and
  `update_media`. Regenerated from the server's own registrations, with the
  20 core-profile tools marked.
- **VS Code described the old `settings.json` shape.** It is `.vscode/mcp.json`
  with a `servers` key, not `mcpServers`.
- **Gemini CLI's remote key is `httpUrl`.** Plain `url` means SSE there and
  does not connect to a streamable HTTP server.

## 1.6.4 (2026-09-09)

### Changed

- **`threadParts` documented as length-checked per part.** The reference said
  only "min 2 parts", so an agent had no reason to expect a long part 3 to be
  refused. It now says every part is measured against every target platform's
  limit, which is what the API enforces.

## 1.6.3 (2026-09-09)

### Changed

- **Instagram `trialReel` documented as Reel-only.** The platform reference
  listed it as a plain boolean, so an agent would happily set it alongside a
  `feed_video` post type, where it has never had any effect. It now says the
  field needs `postTypeOverrides.instagram: "reel"`, and `graduationStrategy`
  is listed with its default and its dependency on `trialReel`.
- **Facebook `shareToStory` and `thumbnailUrl` documented.** Neither was in the
  reference. `thumbnailUrl` is the cover for a video or Reel; Facebook only
  accepts a cover once the video exists, so it is applied after the video
  publishes and lands a moment after the post, and a cover Facebook rejects
  leaves the video up with Facebook's own frame rather than failing the post.

## 1.6.2 (2026-08-22)

### Changed

- Platform count normalized to 15 across the README, the plugin manifest and the
  marketplace entry (they claimed 14 and 16 in different places). Snapchat is
  live; Reddit is excluded from the count while its API approval is pending.

## 1.6.1 (2026-08-20)

- **The tool list said 39; the server serves 51.** The count and the list in
  the README missed `list_platforms`, the three multipart-upload tools, and the
  channel-set and RSS-autopost tools, and still described channel sets, RSS and
  multipart upload as REST-only with "no MCP tool yet" long after each one got
  one. Counted from the server's own registrations this time, both the
  `server.tool` calls and the `registerWidget` ones.

## 1.6.0 (2026-08-19)

- **Snapchat support (16th platform).** Platform lists updated in the README,
  plugin/marketplace descriptions, the channels platform-key list and the
  platform reference, which gains a full Snapchat entry: post types `story`
  (default), `saved_story`, `spotlight`; every post requires exactly ONE media
  file (jpg/png image or mp4 video; Spotlight is video-only, 6-60s); plain
  stories carry no text — the caption is only used as the Spotlight description
  (160 chars) and as a saved-story title fallback. `platformSpecific.snapchat`
  options: `title` (saved-story title, 45 chars), `locale` (Spotlight, default
  `en_US`), `saveToProfile` (Spotlight, default true) — flat or keyed by
  channel ID. Analytics matrix: Snapchat reports impressions, reach, likes,
  comments, shares, clicks and video views; never saves. No first comments.

## 1.5.1 (2026-08-17)

- **The hosted MCP server is documented.** The ChatGPT section claimed
  "BulkPublish does not currently host a remote MCP server" and redirected to
  Zapier — `https://mcp.bulkpublish.com/mcp` has been live for a while, with
  OAuth 2.1 (verified: `/.well-known/oauth-authorization-server` and
  `/.well-known/oauth-protected-resource/mcp` both 200). Replaced with a
  "Hosted server" section.
- **Platform list corrected to the 14 that are actually connectable.** Reddit
  was advertised while switched off pending Reddit API approval, and Tumblr —
  which is live — was missing. Verified against `GET /api/platforms/public`.
  The Reddit page in the platform-reference skill is kept but now carries an
  "unavailable" note rather than reading as available.

## 1.5.0 (2026-08-15)

- **schedule-post skill: documented the new `unconfirmed` platform status and
  `retry_post`'s optional `republish` flag.** `unconfirmed` is terminal — the
  publish request may have reached the platform but its response was lost, so
  the post may already be live; it is never auto-retried. `retry_post` on a
  post with unconfirmed platforms and no failed ones returns 400 with code
  `UNCONFIRMED_REQUIRES_REPUBLISH`; pass `republish: true` (default false)
  only after the user has checked the account and confirmed the post is not
  live — it can duplicate the post. Mirrors webapp `bedafa4`.

## 1.4.3 (2026-08-15)

- **get-analytics skill: metric support matrix re-synced with the server's docs
  audit.** Reddit reports likes/comments/shares and Discord reports
  likes/comments — both were wrongly listed as reporting nothing; X now
  reports `saves` (bookmarks). Only Google Business, Telegram and Tumblr report
  no per-post metrics.

## 1.4.2 (2026-08-08)

- **schedule-post skill: `firstComment` is not a real parameter.** The field list documented `firstComment (string)` as a top-level post param. No such field exists in the API or the MCP tools — an agent following this would pass an unknown key and get no first comment, silently. The auto-reply is `_firstComment` at the **top level of `platformSpecific`**. Also noted that it is unsupported on Discord, Pinterest, TikTok, Google Business and Tumblr, where the main post still publishes and the comment is recorded as failed.

- **Corrects 1.4.1: `reddit.thumbnailUrl` is NOT optional.** The previous entry (and the skill) said Reddit video posts fall back to the video's auto-extracted poster frame. They do not — only the Pinterest half of that change shipped. `webapp/src/lib/platforms/reddit.ts` reads `thumbnailUrl` from `platformSpecific` and fails the publish when it is absent, so **Reddit video posts require it explicitly**. The skill now contrasts this with Pinterest's `coverImageUrl` so the two are not assumed to behave alike.
- **platform-reference skill: Reddit options corrected against the handler.** `title` is **not** required (it defaults to the first line of `content`, truncated to 300 chars); `flairText`, `nsfw` and `spoiler` **do not exist** and were removed; `subreddit` accepts `r/webdev` and `/r/webdev`, not just the bare name; `type` was missing. `platformSpecific.reddit` is keyed by **channel ID** (like Tumblr), which the skill never said. Added the derived post-kind rules, the exactly-one-media-file limit, and the two publish gotchas: Reddit returns HTTP 200 on a rule rejection, and media submissions confirm asynchronously with a 20-second timeout after which a post is failed but may still have appeared — verify before retrying.
- **platform-reference skill: Discord's required `channelId` documented.** The section listed no `platformSpecific` at all, so a post built from it would fail with "No Discord channel selected". Added that a connected Discord channel is an entire *server*, that the inner `channelId` is the Discord text-channel snowflake rather than the BulkPublish channel id, the 10 × 25MB attachment limit, and that publishing uses a global bot token — so failures are permission problems, never a reconnect issue. Dropped the mention of webhooks, which the server does not use.
- **platform-reference skill: Telegram documented as taking no `platformSpecific` options.** Added the URL-fetch media caps (5MB images / 20MB video, well below Telegram's upload limits), that content is sent with no parse mode so Markdown is not rendered, and that text over the 1,024-character caption limit arrives as a second message rather than being truncated.

## 1.4.1 (2026-08-08)

- **platform-reference skill: `pinterest.coverImageUrl` is now optional.** The server falls back to an attached image, then the video's auto-extracted poster frame; publishing fails only when all three are missing.
- **platform-reference skill: `reddit.thumbnailUrl` documented, optional.** Reddit video posts fall back to the video's auto-extracted poster frame when no thumbnail is set.

## 1.4.0 (2026-08-01)

- **Link tracking documented across the skills.** `schedule-post` gains `linkTrackingOverride` (tri-state, default `null`) with an explicit instruction to omit it unless the user asked for a behaviour — `false` is a real "post the links as written", not the same as unset. `get-analytics` gains `linkClicks` / `totalLinkClicks`, including the two rules that matter: never add them to the platform's own `clicks`, and read a 0 as "no tracked link clicks" rather than "nobody clicked", since it also covers tracking being off, the post having no links, or shortening being skipped for a channel's character limit.
- README summarises both, alongside the note that shortening can silently not apply on X and Bluesky.

## 1.3.1 (2026-07-29)

- **LinkedIn company pages are gated separately from personal profiles.** `list_platforms` entries can now carry a `variants` object keyed by channel `accountType`; LinkedIn reports `variants.organization` for company pages, which run on a separate LinkedIn app (Community Management API) with its own review. Pages can be paused for new connections while personal-profile posting is fully live — an agent reading only the platform-level `state` would wrongly tell a user LinkedIn is unavailable, or wrongly offer a company-page connect that can only 403. When a variant blocks a write, the `PLATFORM_DISABLED` error carries an `accountType` naming it.

## 1.3.0 (2026-07-28)

- **Per-metric platform support in `get-analytics`.** Every platform entry of `get_post_metrics` now carries `metricsSupported` and `supportedMetrics`, and the engagement response adds `metricSupport` / `supportedTotals` / `partialTotals` / `conditionalMetrics`. All metric columns are stored as integers defaulting to `0`, so a metric a platform never reports was indistinguishable from a real zero — an agent reading the raw response would confidently tell the user "0 impressions" for a Bluesky post, which has no impressions metric at all. The skill now carries the full per-platform table and an explicit rule: **never report a 0 without checking `supportedMetrics` first.**
- **`metricsDisabledChannels`** documented — X reads are billed, so its per-post sync is opt-in per channel and runs at most weekly. Until it is enabled on the Channels page every X figure stays 0 and refreshing cannot change it.
- Documented the two other legitimate reasons a figure is 0: the 6-hourly snapshot has not run since publish, and Facebook's impressions/reach/clicks need the `read_insights` permission.
- Server-side fixes reflected here: Pinterest now reports likes and comments (previously always 0), Threads post metrics now return at all, and Bluesky now reports saves via bookmarks.
- Plugin description corrected: 14 -> 15 platforms (Tumblr, shipped in 1.2.0).

## 1.2.0 (2026-07-25)

- **Tumblr support (15th platform).** `tumblr` added to the platform character-limit map (32,768) and display names. Tumblr posts accept up to 30 images **or** exactly one video — never both in the same post.
- **Platform availability.** Platforms can now be disabled server-side. Post creation targeting a disabled platform returns 403 `PLATFORM_DISABLED` (distinct from `FEATURE_DISABLED`, which means the plan doesn't include it). Posts already scheduled when a platform is disabled are **held, not failed**, and publish automatically once it is re-enabled — no need to delete and recreate them. `GET /api/platforms` reports the current state of every platform.
- Skills and README updated: platform count 14 -> 15, `tumblr` added to the channel platform-key list, and a full Tumblr entry in the platform reference (post type, media rules, and the channel-ID-keyed `platformSpecific.tumblr` options).

## 1.1.0 (2026-07-24)

- **Team approval** documented across the skills and README:
  - `requestApproval` (boolean, **default `false`**) on post create/update holds a scheduled post for team approval; **forced server-side** for API keys of members whose role lacks `post:publish` (contributors), regardless of the flag.
  - Post objects carry `approvalStatus` (**default `"none"`** | `pending` | `approved` | `rejected`), `approvedBy`, `approvedAt`, `rejectionReason`. `approvalStatus` is orthogonal to `status`: the scheduler skips `pending` and `rejected` posts even when scheduled and overdue.
  - New MCP tools `approve_post` and `reject_post` (mcp-server ≥1.7.0, `POST /api/posts/{id}/approve|reject`) — require a role with `post:approve` (owner, admin, approver); 400 if the post is not awaiting approval, 403 without the role, 404 if not found. Rejection takes an optional `reason` (max 2000 chars).
  - `list_posts` gained the `approvalStatus` filter (the approval queue is `approvalStatus: "pending"`).
  - `publish_post` / `retry_post` return **403 `APPROVAL_REQUIRED`** for roles without `post:publish` — agents must submit for approval instead of retrying.
- Tool count updated to 39 (Posts: 12).

## 1.0.5 (2026-07-18)

- **RSS custom-field tokens** in `schedule-post`: documented that a feed item's own extra leaf fields (namespaced or not) can be used as `{fieldName}` caption tokens beyond the standard set; the webapp editor surfaces a feed's real fields as pills after a preview.

## 1.0.4 (2026-07-18)

- **RSS field mapping** documented in `schedule-post`: the new `fieldMapping` field on `POST/PUT /api/rss-feeds` (caption template with item tokens, `mediaField` enclosure selection with media-required-platform skipping, `stripHtml`, `truncate` smart/hard/skip, `hashtags`, per-channel `channelOverrides`; `null` clears to the default).
- Corrected stale note: RSS autopost now HAS MCP tools (`list/create/update/delete_rss_feed`, mcp-server ≥1.5.0).

## 1.0.3 (2026-07-17)

- Documented three new REST endpoint groups (no MCP tools yet) across skills + README:
  - **Channel Sets** (`/api/channel-sets`) — saved channel groups, 50/org cap, names unique per org (409 `DUPLICATE_NAME`), in `manage-channels`.
  - **RSS Autopost** (`/api/rss-feeds`) — 20 feeds/org, `mode` defaults to `draft` (vs `publish` = auto-publish), changing `feedUrl` re-baselines the feed (no backlog flood), in `schedule-post`.
  - **Multipart media upload** (`/api/media/multipart/create|complete|abort`) — 10MB parts with per-part ETags and retry, videos up to 1GB, in `bulk-publish`.

## 1.0.2 (2026-07-16)

- Skills/docs: 14 platforms (added Reddit, Discord, Telegram); Google Business is `gmb`, not `google_business`.
- Corrected schedule/queue-slot guidance: `get_queue_slot` takes only an optional `timezone`.
- Completed the postFormat set (post/video/reel/story/carousel/thread) and the 7-value post status set.

