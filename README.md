# MemesCrawler

An Android app in Kotlin that fetches memes from Reddit and shows them in a scrolling feed. I built it in college while learning native Android, working out one piece at a time.

How it works:

- Retrofit requests 100 memes at a time from [Meme API](https://github.com/D3vd/Meme_Api), and Gson parses them into Kotlin data classes.
- A `RecyclerView` shows each meme as a card, with Picasso loading the images.
- Posts marked NSFW are replaced with a placeholder.
- If the network request fails, for example with no connection, the app shows an error with a retry button.

The app points to Meme API's old Heroku address, which has shut down, so it no longer works as it is.
