# TikTok Ads & Creative Center API — JavaScript client

Thin client for the API on RapidAPI. No dependencies; needs `fetch` (Node 18+ or a browser).

```js
import { TikTokApi, TikTokApiError } from 'tiktok-ads-creative-center-api';

const api = new TikTokApi({ apiKey: 'YOUR_RAPIDAPI_KEY', host: 'tiktok-ads-creative-center-api1.p.rapidapi.com' });

const { data, pagination, meta } = await api.userPosts({ username: 'tiktok' });
console.log(data.videos.length, meta.cached);

try {
  await api.videoDetail({ aweme_id: '1' });
} catch (error) {
  if (error instanceof TikTokApiError) console.log(error.code, error.retryable);
}
```

Every method returns the whole envelope (`success`, `data`, `pagination`, `meta`) and throws
`TikTokApiError` when `success` is `false`. Pass `raw: true` to get the untouched TikTok response.

| Method | Route |
|---|---|
| `trendingHashtags(params)` | `GET /trending/hashtags` — Trending hashtags |
| `trendingHashtagsDetail(params)` | `GET /trending/hashtags/detail` — Trending hashtag detail |
| `trendingVideos(params)` | `GET /trending/videos` — Top-performing videos |
| `trendingVideosDetail(params)` | `GET /trending/videos/detail` — Top-performing video detail |
| `adsTop(params)` | `GET /ads/top` — Top ads |
| `adsTopDetail(params)` | `GET /ads/top/detail` — Top ad detail |
| `adsFilters(params)` | `GET /ads/filters` — Top ads filter values |
| `adsSpotlight(params)` | `GET /ads/spotlight` — Top ads spotlight |
| `feedTrending(params)` | `GET /feed/trending` — For You feed |
| `userPosts(params)` | `GET /user/posts` — User posts |
| `userInfo(params)` | `GET /user/info` — User profile |
| `userDetail(params)` | `GET /user/detail` — User profile by username |
| `userPlaylists(params)` | `GET /user/playlists` — User playlists |
| `playlistVideos(params)` | `GET /playlist/videos` — Playlist videos |
| `userCollections(params)` | `GET /user/collections` — User collections |
| `videoComments(params)` | `GET /video/comments` — Video comments |
| `videoCommentsReplies(params)` | `GET /video/comments/replies` — Comment replies |
| `searchSuggest(params)` | `GET /search/suggest` — Search suggestions |
| `userStories(params)` | `GET /user/stories` — User stories |
| `userReposts(params)` | `GET /user/reposts` — User reposts |
| `hashtagInfo(params)` | `GET /hashtag/info` — Hashtag info |
| `musicInfo(params)` | `GET /music/info` — Sound info |
| `videoDetail(params)` | `GET /video/detail` — Video detail & no-watermark download |
| `musicPosts(params)` | `GET /music/posts` — Videos using a sound |
| `hashtagPosts(params)` | `GET /hashtag/posts` — Hashtag videos |
| `userProfile(params)` | `GET /user/profile` — Full user profile |
| `userFollowers(params)` | `GET /user/followers` — User followers |
| `userFollowing(params)` | `GET /user/following` — User following |
| `searchVideos(params)` | `GET /search/videos` — Search videos |
| `searchUsers(params)` | `GET /search/users` — Search users |
| `searchHashtags(params)` | `GET /search/hashtags` — Search hashtags |

## Get an API key

Subscribe on RapidAPI (free plan available), then pass your key and the listing's host to the client.

| Listing | Host |
|---|---|
| [TikTok Ads & Creative Center API](https://rapidapi.com/dstore69/api/tiktok-ads-creative-center-api1) | `tiktok-ads-creative-center-api1.p.rapidapi.com` |
| [TikTok Scraper](https://rapidapi.com/dstore69/api/tiktok-scraper49) | `tiktok-scraper49.p.rapidapi.com` |

Guides and examples: [d-store.org](https://www.d-store.org/)
