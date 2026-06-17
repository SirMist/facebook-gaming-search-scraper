[Facebook Gaming Search Scraper](https://apify.com/easyapi/facebook-gaming-search-scraper?fpr=data)

## What does Facebook Gaming Search Scraper do? 🤔

This actor allows you to scrape game information from Facebook Gaming search results. It's perfect for game developers, marketers, and researchers who want to analyze the Facebook gaming ecosystem. The actor uses advanced browser automation to search and extract detailed information about games, including game names, URLs, player counts, and more! 🎯

## Features ✨

- 🔍 Search any game keyword on Facebook Gaming
- 📊 Extract comprehensive game data including:

- Game ID and name
- Game URL
- Thumbnail image
- Game type and player count
- Game category (Instant Games, etc.)
- 🚀 Handles infinite scrolling automatically
- ⚡ Fast and efficient data collection
- 🔒 Uses stealth browser techniques for reliable scraping

## Input Parameters 📝

- `searchQuery`: Your search keyword for games
- `maxItems`: Maximum number of games to scrape

## Use Cases 💡

- Market research for game developers
- Competitive analysis
- Gaming trends analysis
- Player base monitoring
- Game discovery and categorization

## Tips 💪

- Use specific keywords for better results
- Adjust maxItems based on your needs
- Consider running the actor periodically to track changes

### Input Example

A full explanation of an input example in JSON.

```
{
    "searchQuery": "ball",
    "maxItems": 20
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "id": "617940815660752",
        "gameName": "Sort Ball 3D",
        "gameUrl": "https://www.facebook.com/gaming/play/617940745660759/?source=fb_gg_url&ext=1737263662&hash=AeSXP4FA2V0eLC-EGKA",
        "thumbnailUrl": "https://scontent-ams4-1.xx.fbcdn.net/v/t39.2081-1/231456211_965795357541961_4666965615938218824_n.png?stp=dst-png_s120x120&_nc_cat=110&ccb=1-7&_nc_sid=699440&_nc_ohc=_1auF_J4TdEQ7kNvgELMq48&_nc_zt=24&_nc_ht=scontent-ams4-1.xx&_nc_gid=ALmDyRcUJX321Whh_qDUCYv&oh=00_AYDJWtKX_YFYxajDkvDMKLBkFKSoY00xHySMu2jRWGSFBg&oe=678E4E28",
        "gameInfo": "Instant Game · Puzzle games · 38K players",
        "type": "INSTANT_GAMES"
    },
    {
        "id": "760755571699685",
        "gameName": "Ball Sort Puzzle",
        "gameUrl": "https://www.facebook.com/gaming/play/760365448405364/?source=fb_gg_url&ext=1737263662&hash=AeSLC4_QS9pecGrn4RI",
        "thumbnailUrl": "https://scontent-ams4-1.xx.fbcdn.net/v/t39.2081-1/302411538_760762528365656_2165728504343463229_n.png?stp=dst-png_s120x120&_nc_cat=1&ccb=1-7&_nc_sid=699440&_nc_ohc=iWK7N9vUa-UQ7kNvgF4HoLW&_nc_zt=24&_nc_ht=scontent-ams4-1.xx&_nc_gid=ALmDyRcUJX321Whh_qDUCYv&oh=00_AYArMV9VqctX183GHH7Six22NLGJZvJS5qhVy484aoLRTg&oe=678E6F8B",
        "gameInfo": "Instant Game · Puzzle games · 105K players",
        "type": "INSTANT_GAMES"
    },
    ...
]
```

## Related Actors

- 🎮 [Steam Store Search Scraper](https://apify.com/easyapi/steam-store-search-scraper) - Extract comprehensive game data from Steam store listings including titles, prices, reviews and platforms
- 🎮 [PlayStation Games Scraper](https://apify.com/easyapi/playstation-games-scraper) - Scrape PlayStation game details including titles, descriptions, platforms and release dates
- 🎮 [Steam Reviews Scraper](https://apify.com/easyapi/steam-reviews-scraper) - Extract detailed game reviews and ratings from Steam with comprehensive user feedback data
- 🎮 [GameSpot Search Scraper](https://apify.com/easyapi/gamespot-search-scraper) - Scrape games, articles, videos and reviews from GameSpot based on keywords
- 📺 [YouTube Gaming Trends Scraper](https://apify.com/easyapi/youtube-gaming-trends-scraper) - Extract trending gaming videos from YouTube Gaming section with comprehensive metrics
- 🎮 [GOG.com Game Data Scraper](https://apify.com/easyapi/gog-com-game-data-scraper) - Scrape detailed game information including prices, features and screenshots
- 📱 [Facebook Posts Search Scraper](https://apify.com/easyapi/facebook-posts-search-scraper) - Extract posts from Facebook search results with detailed engagement metrics
- 📱 [Facebook Videos Scraper](https://apify.com/easyapi/facebook-videos-scraper) - Scrape Facebook Watch videos data including video details and creator information
- 🎥 [YouTube Video Data Scraper](https://apify.com/easyapi/youtube-video-data-scraper) - Extract comprehensive video metadata from YouTube videos
- 🎥 [YouTube Search Scraper](https://apify.com/easyapi/youtube-search-scraper) - Fetch search results from YouTube without requiring account login
- 🎮 [Twitch Categories Scraper](https://apify.com/easyapi/twitch-categories-scraper) - Extract game category data including details, tags and viewer counts
- 🎮 [Twitch Videos Scraper](https://apify.com/easyapi/twitch-videos-scraper) - Get comprehensive video data including creator details and game information
- 🎮 [Twitch Channel Scraper](https://apify.com/easyapi/twitch-channel-scraper) - Extract channel data including streamer details and live stream information
- 📊 [YouTube Channel Statistics Scraper](https://apify.com/easyapi/youtube-channel-statistics-scraper) - Get comprehensive YouTube channel statistics and performance metrics
- 🔍 [YouTube Video Statistics Scraper](https://apify.com/easyapi/youtube-video-statistics-scraper) - Extract detailed video statistics including views, likes and engagement data