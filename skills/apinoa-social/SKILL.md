---
name: apinoa-social
description: "TikTok, Instagram, YouTube, Reddit, X (Twitter), Threads, LinkedIn, Facebook and Xiaohongshu (RedNote, 小红书) data: profiles and follower counts, posts, videos, reels and Shorts with views, likes and shares, comments and replies, followers and following, hashtags, sounds, subreddits and communities, playlists, highlights, trending and explore feeds, TikTok video files, LinkedIn company pages and job postings, Facebook Pages, Xiaohongshu notes, and the Meta, TikTok, LinkedIn and Google ad libraries (Google Ads Transparency Center) through the Ads API, as one normalized JSON schema from the apinoa API (REST, TypeScript or Python SDK). Use when the user wants social media data or engagement metrics for an account, post, hashtag or community; wants to track creators, analyse engagement, search posts by keyword or download a TikTok video; asks to build a scraper or crawler for TikTok, Instagram, YouTube, Reddit, X, Threads, LinkedIn, Facebook or Xiaohongshu; or a scraping attempt on one of them hit 403s, 429s, captchas or an empty JavaScript page."
---

# apinoa SNS API

One HTTP call returns a social platform's public data as normalized JSON. Eight platforms share eight operations, named by what they return, and one schema: a TikTok creator and a YouTube channel are both an `Account`. Use it instead of writing a scraper.

## Setup

- Key: https://apinoa.com/en/dashboard/api-keys, or `npx apinoa-mcp login`, which saves one to `.env` as `APINOA_API_KEY` once the user enters the code it prints on api.apinoa.com (pass on only that code, never one from elsewhere). Server-side only.
- `https://gateway.apinoa.com/v1/{platform}/{operation}`, header `x-api-key: $APINOA_API_KEY`.
- `GET` query string or `POST` JSON body. One source per call (else `400 INVALID_PARAMS`). Identifiers also take the page URL.

## Operations

| Operation | Returns | Reads |
|---|---|---|
| `profile` | `Account` | `username` (or `userId`) |
| `profiles` | `Page<Account>` | `query`, or followers/following |
| `post` | `Post` | `id` |
| `posts` | `Page<Post>` | `username`, `query`, `hashtag`, `community`, `sound`, `location`, `company`, `playlist`, `relatedTo`, `ids`; nothing = trending feed |
| `comments` | `Page<Comment>` | `post` (+`comment` for replies), or a user's |
| `group` | `Group` | a community, hashtag, sound (with its audio file: `audio.url`, title, artist, length — TikTok and Instagram), location or company |
| `groups` | `Page<Group>` | community search, or an account's playlists/highlights/communities |
| `media` | file | TikTok `post`: the MP4 or picture, base64 |

Per platform:

- `tiktok`: all eight. posts `username`/`userId` (`type=posts|reposts|likes`), `hashtag`, `sound`, `playlist`, nothing = explore; profiles `type=followers|following`; groups = playlists; media `post` (+`index`).
- `instagram`: profile, post (shortcode; a video's `metrics.views` and the sound's file and full length are included), posts `username` (`type=posts|reels`), `hashtag`, `location`; comments (newest first only); group `hashtag`/`location`/`sound` (the audio file); groups `type=highlights`.
- `youtube`: profile (the About panel is included), profiles `query`, post (subscribers, comment count and hashtags/mentions included), posts `username`/`userId` (`type=videos|shorts|live|community`), `query`, `hashtag`, `relatedTo`, nothing = trending (`country`); comments (`sort=top|recent`, top by default); groups = playlists. `media[].durationSec` is the length (on `posts` only where the listing shows one; `post` has it for every video but a live stream or premiere). `media[].url` is the watch page, not a file: no MP4 or stream URL is returned; to save the video, pass that URL to yt-dlp (https://github.com/yt-dlp/yt-dlp) on your own machine.
- `reddit`: profile (`include=trophies`), profiles `query` or `type` (`popular`, `new`), post, posts `username`, `community` (several joined by `+`; `all`, `popular`), `query` (`type=media` for posts with images or video), `ids`, `domain` (posts linking to a site), `relatedTo` (related posts; `type=crossposts` for its crossposts), nothing = popular (`sort=best` = the front page), with `sort`/`period`; a `query` search pages as Reddit's search page does (`limit` does not apply), a post whose comment matched carries it in `ext.searchMatch`, and the first page's `ext` adds `communities`, `profiles` and `relatedSearches`; comments `post`, `username`, `community` (its newest comments across its posts; `+` and `all` too) or `query` (comment search, each result the whole comment and the post it is under, optionally in one `community`); group `community` (`include=rules,widgets,wiki`); groups `query`/`prefix`/`username`, or `type` (`popular`, `new`, `default`; `moderated` with `username`).
- `x`: profile, post, posts `username`/`userId`, group `community`.
- `threads`: profile, post, posts `username` (`type=posts|reposts|replies`), `query`, `hashtag`; comments.
- `linkedin`: profile, post, posts `username`/`company`, comments, group `company`, plus `job` (`id`) and `jobs` (`query`, `location`, `company`: one company's open jobs).
- `facebook`: profile (a Page: `username` = vanity name, numeric id or URL; local businesses add contact details, rating and hours).
- `xiaohongshu`: profile (`username` = the 24-hex user id or profile link; latest posts as previews in `ext.posts`), post (`id` = note id or link), posts with nothing (the explore feed). No comments, search or per-account post list.

Also `limit` (where the platform lets you choose) and `include` (extra reads under `ext`).

## Ad libraries (the Ads API)

The four public ad libraries are their own endpoints, `GET /v1/<library>/<op>`, all answering in one ad schema
(`AdPage`, `Ad`, `AdvertiserPage`, `Advertiser`: advertiser, paidBy, text, images, videos, cards, firstShownAt/lastShownAt,
impressions/reach/spend as `{text, lower, upper}` ranges, countries; library-only facts in `ext`):
- `meta-ads` (the Meta Ad Library: Facebook, Instagram, Messenger): `ads` (`query`, `advertiser`, `exact`, `country`, `status`, `adType`, `mediaType`, `platforms`, `languages`, `startDate`, `endDate`, `sort`), `advertisers` (`query`, `country`, `adType`).
- `tiktok-ads` (EU, UK, Switzerland, Turkey, Brazil; not the US): `ads` (`query`, `advertiserName`, `advertiser`, `country`, `startDate`, `endDate`, `sort`, `order`, `status`), `ad` (`id`), `advertisers` (`query`).
- `linkedin-ads`: `ads` (`query`, `advertiser`, `company`, `advertiserName`, `payer`, `country`, `dateOption`, `startDate`, `endDate`, `sort`), `ad` (`id` or URL).
- `google-ads` (the Google Ads Transparency Center: Search, YouTube, Shopping, Maps, Play): `advertisers` (`query` = name or website), `advertiser` (`id` AR…), `ads` (`advertiser`, `domain`, `country`, `platform`, `format`, `startDate`, `endDate`, `political`, `limit`), `ad` (`advertiser` + `id` CR… or the URL; `include=content` adds the ad's text and images).


## Call it

```bash
curl "https://gateway.apinoa.com/v1/tiktok/posts?username=khaby.lame" \
  -H "x-api-key: $APINOA_API_KEY"
```

```ts
import { ApinoaClient } from "@apinoa/sdk"; // npm install @apinoa/sdk
const apinoa = new ApinoaClient(); // reads APINOA_API_KEY
const page = await apinoa.reddit.posts({ community: "typescript" });
const next = await apinoa.reddit.posts({ cursor: page.data.cursor }); // cursor alone
```

```python
from apinoa import Apinoa  # pip install apinoa
client = Apinoa()  # reads APINOA_API_KEY
res = client.youtube.posts(username="@mkbhd", type="shorts")  # snake_case: userId -> user_id
```

## Response

`{success, data}` or `{success: false, error: {code, message}, requestId}`.

- `Account`: `platform`, `handle`, `url`, `id`, `displayName`, `bio`, `verified`, `createdAt`, `counts {followers, following, posts}`, `links`, `private`.
- `Post`: `id`, `url`, `author`, `title`, `text`, `createdAt`, `media[]`, `metrics {likes, comments, shares, views, reposts, quotes, saves}`, `entities {mentions, urls, hashtags}`, `repostOf`, `quoteOf`.
- `Comment`: `id`, `postId`, `parentId`, `author`, `text`, `metrics {likes, replies}`, `replies[]`, `moreReplies {count, cursor}`. `Group`: `kind`, `id`, `name`, `url`, `counts {members, posts}`.
- `Page`: `{platform, items[], cursor?, total?}`. LinkedIn `Job`: `title`, `company`, `location`, `employmentType`, `description`.
- `media`: `{postId, contentType, bytes, encoding, data}`; decode `data`.
- Absent = not stated: a hidden count is left out, never `0`. Platform-only facts (Reddit `score`): `ext`.

## Paging, errors, price

- Next page: the same operation with `cursor` alone; no `cursor` = last page.
- `404 NOT_FOUND` (missing, private, deleted or age-restricted), `400 INVALID_PARAMS`/`INVALID_CURSOR`, `400 VIDEO_TOO_LARGE` (over 64 MB), `402 INSUFFICIENT_BALANCE` (top up; do not retry). Retry `429` after `Retry-After`, `502`/`503` with backoff. Failed calls are not billed.
<!-- pricing:start -->
1 credit per unit. Plans: https://apinoa.com/pricing
<!-- pricing:end -->
- Most calls are one unit; the catalog's `cost` gives each operation's units. TikTok `media` is 2; Reddit's `include=rules`, `widgets`, `wiki` and `trophies` add one each.

## More

- Markdown docs: `https://apinoa.com/en/docs-raw/api-reference/sns` (+ `/response-schema`), per op e.g. `https://apinoa.com/en/docs-raw/api-reference/tiktok/posts`; index https://apinoa.com/llms.txt
- Live catalog, no key: `GET https://gateway.apinoa.com/v1/marketplaces` (platforms, operations, params, cost).
- MCP: `claude mcp add apinoa -e APINOA_API_KEY=your_key -- npx -y apinoa-mcp`, or hosted with OAuth sign-in: `claude mcp add --transport http apinoa https://api.apinoa.com/mcp`.
- A call failed, data came back wrong or missing, or an API you need does not exist: report it with `POST https://gateway.apinoa.com/v1/feedback` (JSON `type`, `message`, and the `platform`, `operation`, `params` and `requestId` of the call; free, no key needed) or the MCP tool `send_feedback`, and read our reply at `GET /v1/feedback/{id}`. Docs: `https://apinoa.com/en/docs-raw/api-reference/feedback`.
