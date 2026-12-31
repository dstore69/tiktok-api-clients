# TikTok Ads & Creative Center API — Python client

Thin client for the API on RapidAPI. Standard library only, Python 3.8+.

```python
from tiktok_ads_creative_center_api import TikTokApi, TikTokApiError

api = TikTokApi(api_key="YOUR_RAPIDAPI_KEY", host="tiktok-ads-creative-center-api1.p.rapidapi.com")

result = api.user_posts(username="tiktok")
print(len(result["data"]["videos"]), result["meta"]["cached"])

try:
    api.video_detail(aweme_id="1")
except TikTokApiError as error:
    print(error.code, error.retryable)
```

Every method returns the whole envelope (`success`, `data`, `pagination`, `meta`) and raises
`TikTokApiError` when `success` is `false`. Pass `raw=True` to get the untouched TikTok response.

| Method | Route |
|---|---|
| `trending_hashtags(...)` | `GET /trending/hashtags` — Trending hashtags |
| `trending_hashtags_detail(...)` | `GET /trending/hashtags/detail` — Trending hashtag detail |
| `trending_videos(...)` | `GET /trending/videos` — Top-performing videos |
| `trending_videos_detail(...)` | `GET /trending/videos/detail` — Top-performing video detail |
| `ads_top(...)` | `GET /ads/top` — Top ads |
| `ads_top_detail(...)` | `GET /ads/top/detail` — Top ad detail |
| `ads_filters(...)` | `GET /ads/filters` — Top ads filter values |
| `ads_spotlight(...)` | `GET /ads/spotlight` — Top ads spotlight |
| `feed_trending(...)` | `GET /feed/trending` — For You feed |
| `user_posts(...)` | `GET /user/posts` — User posts |
| `user_info(...)` | `GET /user/info` — User profile |
| `user_detail(...)` | `GET /user/detail` — User profile by username |
| `user_playlists(...)` | `GET /user/playlists` — User playlists |
| `playlist_videos(...)` | `GET /playlist/videos` — Playlist videos |
| `user_collections(...)` | `GET /user/collections` — User collections |
| `video_comments(...)` | `GET /video/comments` — Video comments |
| `video_comments_replies(...)` | `GET /video/comments/replies` — Comment replies |
| `search_suggest(...)` | `GET /search/suggest` — Search suggestions |
| `user_stories(...)` | `GET /user/stories` — User stories |
| `user_reposts(...)` | `GET /user/reposts` — User reposts |
| `hashtag_info(...)` | `GET /hashtag/info` — Hashtag info |
| `music_info(...)` | `GET /music/info` — Sound info |
| `video_detail(...)` | `GET /video/detail` — Video detail & no-watermark download |
| `music_posts(...)` | `GET /music/posts` — Videos using a sound |
| `hashtag_posts(...)` | `GET /hashtag/posts` — Hashtag videos |
| `user_profile(...)` | `GET /user/profile` — Full user profile |
| `user_followers(...)` | `GET /user/followers` — User followers |
| `user_following(...)` | `GET /user/following` — User following |
| `search_videos(...)` | `GET /search/videos` — Search videos |
| `search_users(...)` | `GET /search/users` — Search users |
| `search_hashtags(...)` | `GET /search/hashtags` — Search hashtags |

## Get an API key

Subscribe on RapidAPI (free plan available), then pass your key and the listing's host to the client.

| Listing | Host |
|---|---|
| [TikTok Ads & Creative Center API](https://rapidapi.com/dstore69/api/tiktok-ads-creative-center-api1) | `tiktok-ads-creative-center-api1.p.rapidapi.com` |
| [TikTok Scraper](https://rapidapi.com/dstore69/api/tiktok-scraper49) | `tiktok-scraper49.p.rapidapi.com` |

Guides and examples: [d-store.org](https://www.d-store.org/)
