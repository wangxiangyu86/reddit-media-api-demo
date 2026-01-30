# reddit-media-api-demo
This repository contains a small personal development project that demonstrates responsible use of the Reddit API.  The project reads publicly available media metadata for learning and experimentation purposes. It operates in read-only mode and follows Reddit API rate limits and platform policies.  This is not a scraping or redistribution tool.


import praw

reddit = praw.Reddit(
    client_id="CLIENT_ID",
    client_secret="CLIENT_SECRET",
    user_agent="media-demo by u/yourusername"
)

for post in reddit.subreddit("videos").hot(limit=5):
    print(post.title, post.url)
