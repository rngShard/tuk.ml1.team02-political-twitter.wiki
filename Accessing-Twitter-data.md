Official [Twitter API docs](https://developer.twitter.com/en/docs)
- respective [tweet-reprentation JSON format](https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/intro-to-tweet-json)
  - structured, hierarchical representation; for accumulation purposes, we may consider saving historic tweet data as exactly those JSONs first to then format them as needed for *word embedding* and *qualitative analysis*. JSON's always a good fall-back structure
- python library *Tweepy* (`pip install tweepy`) seems to be able to handle any API interactions; though the API offers a full RESTful interface, so no specific need for a dedicated library per-se 
- API tokens can be optained for any Twitter account with an associated phone number
  - Have created a Twitter account dedicated to this project, tokens can be shared for all (separate json-file; only after making this repository private upon everybody joining)
  - Quick Twitter usecase tutorial: [Youtube - Twitter Sentiment Analysis - Learn Python for Data Science #2](https://www.youtube.com/watch?v=o_OZdbCzHUA)