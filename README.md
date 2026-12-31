# TikTok API clients — JavaScript and Python

Thin, dependency-free clients for a TikTok data API: Creative Center trending hashtags, top ads and
top-performing videos by country, plus user, video, comment, hashtag and sound data. 31 endpoints, JSON in a single envelope.

- [JavaScript client](js/README.md): Node 18+ or a browser, TypeScript types included
- [Python client](python/README.md): standard library only, Python 3.8+

## Get an API key

Subscribe on RapidAPI (free plan available), then pass your key and the listing's host to the client.

| Listing | Host |
|---|---|
| [TikTok Ads & Creative Center API](https://rapidapi.com/dstore69/api/tiktok-ads-creative-center-api1) | `tiktok-ads-creative-center-api1.p.rapidapi.com` |
| [TikTok Scraper](https://rapidapi.com/dstore69/api/tiktok-scraper49) | `tiktok-scraper49.p.rapidapi.com` |

Guides and examples: [d-store.org](https://www.d-store.org/)

## Endpoints

| Route | What it returns |
|---|---|
| `GET /trending/hashtags` | Trending hashtags |
| `GET /trending/hashtags/detail` | Trending hashtag detail |
| `GET /trending/videos` | Top-performing videos |
| `GET /trending/videos/detail` | Top-performing video detail |
| `GET /ads/top` | Top ads |
| `GET /ads/top/detail` | Top ad detail |
| `GET /ads/filters` | Top ads filter values |
| `GET /ads/spotlight` | Top ads spotlight |
| `GET /feed/trending` | For You feed |
| `GET /user/posts` | User posts |
| `GET /user/info` | User profile |
| `GET /user/detail` | User profile by username |
| `GET /user/playlists` | User playlists |
| `GET /playlist/videos` | Playlist videos |
| `GET /user/collections` | User collections |
| `GET /video/comments` | Video comments |
| `GET /video/comments/replies` | Comment replies |
| `GET /search/suggest` | Search suggestions |
| `GET /user/stories` | User stories |
| `GET /user/reposts` | User reposts |
| `GET /hashtag/info` | Hashtag info |
| `GET /music/info` | Sound info |
| `GET /video/detail` | Video detail & no-watermark download |
| `GET /music/posts` | Videos using a sound |
| `GET /hashtag/posts` | Hashtag videos |
| `GET /user/profile` | Full user profile |
| `GET /user/followers` | User followers |
| `GET /user/following` | User following |
| `GET /search/videos` | Search videos |
| `GET /search/users` | Search users |
| `GET /search/hashtags` | Search hashtags |

## License

MIT
