# Changelog

## 0.1.29

- Every skill states prices in credits per unit, with a link to the plans, instead of a dollar rate per unit.

## 0.1.28

- `apinoa-social`: Xiaohongshu (RedNote): `profile`, `post` and `posts` (the explore feed).

## 0.1.27

- `apinoa-serp`: Google place `reviews`, five per order (`relevant`, `newest`, `highest`, `lowest`).

## 0.1.26

- `apinoa-answers`: `near` asks Google AI Overviews, Google AI Mode, ChatGPT, Gemini and Meta AI from a city or state; the answer names it in `ext.location`. New error `LOCATION_UNAVAILABLE`.
- `apinoa-serp`: Google Shopping takes `near` or `uule`.

## 0.1.25

- `apinoa-social`: the ad libraries moved to the Ads API, with endpoints of their own (`meta-ads`, `tiktok-ads`, `linkedin-ads`, `google-ads`) and one ad schema. `facebook/ads`, `tiktok/ads|ad|advertisers` and `linkedin/ads|ad` are gone; `google-ads/profiles|profile` are now `advertisers|advertiser`.

## 0.1.24

- `apinoa-social`: the ad libraries of TikTok (`ads`, `ad`, `advertisers`), LinkedIn (`ads`, `ad`) and the Google Ads Transparency Center (`google-ads`: `profiles`, `profile`, `ads`, `ad`), beside Meta's.

## 0.1.23

- `apinoa-social`: Reddit's newest comments of a community (`comments?community=`), comment search (`comments?query=`), posts by linked site (`posts?domain=`), related posts and crossposts (`posts?relatedTo=`), media search (`type=media`), the front page (`sort=best`), several communities joined by `+`, the community and profile directories (`groups?type=`, `profiles?type=`), the communities a user moderates, and a community's widgets and wiki (`group?include=`).

## 0.1.22

- `apinoa-serp`: Brave Search is no longer offered.

## 0.1.21

- `apinoa-answers`: Baidu Wenxin (文心助手) is an engine, `baidu-wenxin` (`POST /v1/baidu-wenxin/answer`), asked from CN, US, KR or JP. It answers mostly in Chinese and lists every page it read in `sources` (none `cited`: the answer has no citation marks).

## 0.1.20

- `apinoa-serp`: Brave Search is an engine, `brave` (`search` for web, news, images and videos, and `suggestions`, 34 markets). The AI answer Brave shows above its results comes as an `aiOverview` item whose answer engine is `brave-ai-answers`.

## 0.1.19

- `apinoa-answers`: Meta AI is an engine, `meta-ai` (`POST /v1/meta-ai/answer`). It declines some prompts, shopping questions among them, with `outcome: "refused"`.

## 0.1.18

- `apinoa-answers`: ByteDance's engine is the platform `doubao` (`POST /v1/doubao/answer`). `dola`, its former id, still answers.

## 0.1.17

- `apinoa-answers` names the `dola` engine Doubao (豆包), ByteDance's name for it. The platform id `dola` is unchanged.

## 0.1.16

- `apinoa-answers` covers Alibaba Qwen Chat (`qwen`): ten countries including mainland China, follow-ups with `conversation`, citations tied to the text. Qwen thinks and often searches before it answers: allow 240 s.

## 0.1.15

- `apinoa-social`: YouTube `media[].url` is the video's watch page, not a file. To save the video, pass it to yt-dlp. `media[].durationSec` is the length.
- `apinoa-social`: a Reddit `query` search returns the comment that matched (`ext.searchMatch`). Its first page also lists the communities, profiles and related searches Reddit shows beside the posts (`ext.communities`, `ext.profiles`, `ext.relatedSearches`), at no extra unit.

## 0.1.14

- Every skill says how to report a failed call, wrong or missing data, or an API you need: `POST /v1/feedback` or the MCP tool `send_feedback`, free and without a key, with the reply at `GET /v1/feedback/{id}`.

## 0.1.13

- `apinoa-answers` covers ByteDance Dola (`dola`): ten countries, follow-ups with `conversation`. Dola lists its sources but does not tie them to sentences, so `citations` is empty and `cited` is false.

## 0.1.12

- `apinoa-social`: the small extra requests no longer cost extra units: Instagram video views and sound, YouTube channel About and @handle lookup, the watch page beside a video, TikTok username and hashtag-name lookups, LinkedIn company-name lookups. Only TikTok `media` (2) and Reddit's extras still add units.

## 0.1.11

- `apinoa-social`: Instagram video views, Instagram `include=audio`, YouTube's watch-page fields (subscribers, comment count, hashtags) and YouTube comments `sort=recent` no longer cost an extra unit.

## 0.1.10

- `apinoa-social`: Instagram `post` takes `include=audio` (the sound's file and full length, one more unit); YouTube comments take `sort=top|recent` (top is the default; recent is one more unit).

## 0.1.9

- `apinoa-social`: an Instagram video post now states `metrics.views` (one more unit); YouTube `post` takes `include=watch` (subscribers, comment count, hashtags and mentions, one more unit).

## 0.1.8

- `apinoa-social`: a sound's own audio file — `group` with `sound` returns the track (`audio.url`, title, artist, length) for TikTok and Instagram.

## 0.1.7

- New skill `apinoa-ocr`: the OCR API (`POST /v1/ocr`), the text in an image with each region's position and confidence, one credit per image.
- `apinoa-image-translate` covers translation only; reading text without translating it moved to `apinoa-ocr`.

## 0.1.6

- New skill `apinoa-company`: a website's technologies and the vendors its domain holds accounts with, from the domain.
- `apinoa-social` covers Facebook (Pages and the Ad Library) and LinkedIn jobs by `company`.
- `apinoa-answers` covers Microsoft Copilot.

## 0.1.5

- The plugin connects to the hosted MCP server (`https://api.apinoa.com/mcp`) instead of starting `apinoa-mcp` on your computer.
- You sign in with your apinoa account through `/mcp`; the plugin no longer asks for an API key when enabled.

## 0.1.4

- The plugin runs `apinoa-mcp@0.2.8`.
- Every skill says how to get a key from the terminal (`npx apinoa-mcp login`) and how to add the hosted MCP server (`https://api.apinoa.com/mcp`, OAuth sign-in).

## 0.1.3

- The marketplace skill's Walmart example uses a product that is listed; the old id answered
  `404 PRODUCT_NOT_FOUND`.

## 0.1.2

- The plugin runs `apinoa-mcp@0.2.7`.

## 0.1.1

- The plugin runs `apinoa-mcp@0.2.6`, a pinned version, instead of the newest one.
- The README says what data the skills and the MCP server send, and where.

## 0.1.0

- Five skills: `apinoa-marketplace`, `apinoa-social`, `apinoa-serp`, `apinoa-answers` and `apinoa-image-translate`.
- A Claude Code plugin bundling them with the apinoa MCP server; it asks for your API key when enabled.
