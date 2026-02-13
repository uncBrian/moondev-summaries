# Day 28 day 28   getting tweets from twitter for free for sentiment.en

*Summary generated from transcript*

---

# Day 28: Getting Tweets from Twitter for Free for Sentiment Analysis

## Overview
This video (Day 28 of an algorithmic trading/ML series) demonstrates **free Twitter tweet scraping** using the `twikit` Python library to collect sentiment data, bypassing the expensive official Twitter API (~$5K/month). Focuses on setup, authentication, filtering spam, pagination, rate limit handling, and saving to CSV. Aimed at feeding data into future trading models (e.g., ML-based sentiment signals for stocks/crypto like Solana). Emphasizes rapid prototyping with a **throwaway Twitter account**. No full trading strategies yet—just raw data pipeline. Tested on Mac/Python 3.11.9.

## Key Concepts & Technical Details
- **Core Idea**: Twitter as prime **sentiment data source** for trading signals. Aggregate "what everybody's talking about" into ML models/strategies (unspecified for now).
- **No Trading Algorithms Yet**: Pure data collection. Future: Sentiment scoring → trading signals.
- **Scraping Flow**:
  1. Login once, save cookies.
  2. Search query (e.g., `'Solana'`).
  3. Paginate via `tweets.next()` until `minimum_tweets` reached.
  4. Filter spam.
  5. Extract fields, append to CSV.
- **Tweet Fields Collected** (via `twikit` objects):
  | Field          | Description                  |
  |----------------|------------------------------|
  | `tweet_count` | Sequential count             |
  | `username`    | `tweet.user.name`            |
  | `text`        | Tweet content                |
  | `created_at`  | Timestamp                    |
  | `retweet_count` | Retweet count              |
  | `favorite_count` | Like count                |
  | `reply_count` | Reply count                  |
  *(More fields like `quote_count` available in `twikit` docs.)*
- **Filtering**: `should_ignore_tweet(text)` checks if any `ignore_list` word (lowercase) in `text.lower()`.
  - Default `ignore_list`: `['t.co' (links), 'telegram', 'join', 'discount', 'pay']` → Avoids spam/promos for "true sentiment."
- **Rate Limiting**: Catches `TooManyRequests` (`e`), waits until `e.rate_limit_reset` (parsed via `datetime.fromtimestamp()`).
- **Pagination & Sleeps**: `get_tweets(tweets)` fetches batch, sleeps `random.randint(2,6)`s between calls to mimic human behavior.
- **No Math/Stats**: Data prep only. Future videos implied for sentiment (e.g., NLP scoring).

**Full Code Skeleton** (imports + key functions):
```python
import httpx  # Optional monkey patch
from twikit import Client
from twikit.exceptions import TooManyRequests
import time, datetime, csv, random
import dont_share as D  # username, email, password

# Optional httpx monkey patch (for Mac/Python 3.11.9 compat)
def patch_client(client, **kwargs):
    return original_client(client, **kwargs)  # Transcript approx
httpx.Client = patch_client  # Test without first

def get_tweets(tweets=None):
    if tweets is None:
        print(f"{datetime.now()}: Getting tweets...")
        tweets = client.search_tweet(query=query, product='LatestTweetLine', count=???)  # Docs for count
        time.sleep(random.randint(2,6))
    else:
        print(f"{datetime.now()}: Getting next tweets...")
        time.sleep(random.randint(1,??))  # Tune
        tweets = tweets.next()
    return tweets

def should_ignore_tweet(text, ignore_list):
    return any(word.lower() in text.lower() for word in ignore_list)

# Main
client = Client('en-US')
client.load_cookies('cookies.json')  # After first login
query = 'Solana'
minimum_tweets = 50  # Or 500+
ignore_list = ['t.co', 'telegram', 'join', 'discount', 'pay']
tweet_count = 0
tweets = None

while tweet_count < minimum_tweets:
    tweets = get_tweets(tweets)
    if not tweets:
        print(f"{datetime.now()}: No tweets found.")
        break
    for tweet in tweets:
        if should_ignore_tweet(tweet.text, ignore_list): continue
        tweet_count += 1
        tweet_data = [tweet_count, tweet.user.name, tweet.text, tweet.created_at,
                      tweet.retweet_count, tweet.favorite_count, tweet.reply_count]
        print(tweet_data)
        with open('tweets.csv', 'a', newline='') as file:
            csv.writer(file).writerow(tweet_data)
print(f"{datetime.now()}: Tweet count is {tweet_count}")
```

## Development Tips & Best Practices
- **Credentials**: Store in `dont_share.py` (gitignore it). **Throwaway account only**—scraping sustainability unknown.
- **Sleeps**: Random 2-6s prevents bans/detection. **Tune per run** (start conservative).
- **CSV Init**: Create empty `tweets.csv` with headers first:
  ```python
  with open('tweets.csv', 'w', newline='') as file:
      csv.writer(file).writerow(['tweet_count', 'username', 'text', 'created_at', 'retweet_count', 'favorite_count', 'reply_count'])
  ```
- **Testing**: Start `minimum_tweets=50`, scale to 500+. Monitor console/CSV appends.
- **Customization**:
  - `search_type`: `'latest'` (default) or `'top'` (check docs).
  - Query: Tickers (e.g., 'AAPL', 'BTC').
  - Ignore list: Add/remove based on domain (e.g., keep links?).
- **Pitfalls**:
  - Missing `cookies.json` → Fails (generate first).
  - Rate limits → Auto-handled, but long waits possible.
  - Platform diffs: Test patch on Mac/3.11.9; skip if PC works.
  - Spam overload: Always filter.

**Optimization**: Reuse cookies (no relogin). Paginate efficiently. Run in loops for historical data.

## Tools & Technologies
- **Primary Library**: `twikit` (`pip install twikit`)—scrapes without API.
- **Auth/Storage**:
  - `cookies.json`: Auto-saved post-login.
  - CSV: `tweets.csv` (append mode `'a', newline=''`).
- **Libs**: `httpx` (patching), `time`, `datetime`, `csv`, `random`.
- **Docs**: twikit GitHub/PyPI for full fields, params (e.g., `product='LatestTweetLine'`, counts).
- **Env**: Python 3.11.9 (Mac). New terminal: `pip install twikit`.

## Actionable Insights
1. **Setup Throwaway Account**: New Twitter → Get username/email/password → `dont_share.py`.
2. **First Login** (run once):
   ```python
   client = Client('en-US')
   client.login(auth_info_1=D.username, auth_info_2=D.email, password=D.password)
   client.save_cookies('cookies.json')
   ```
3. **Create Empty CSV**: Headers as above.
4. **Run Scraper**: Set `query`, `minimum_tweets`, execute main loop. Appends live.
5. **Validate**: Check `tweets.csv` rows, console logs. Test 50 → 500 tweets.
6. **Scale**: 5K+ tweets (play with sleeps). Integrate to DB/ML pipeline.

## Important Notes & Warnings
- **Risks**: **Violates Twitter TOS**—**ban possible** (account/data loss). **Throwaway account mandatory**. Unknown longevity (e.g., logouts, blocks).
- **Limitations**: Slow (sleeps), unofficial (breaks if Twitter changes). No real-time guarantees. Fresh lib—**test rigorously**.
- **Edge Cases**:
  - No tweets: Breaks gracefully.
  - All spam: May never hit `minimum_tweets`.
  - Rate limit: Waits `rate_limit_reset - now()`.
  - Login expires: Rerun login snippet.
- **No Guarantees**: "Pretty new"—tune sleeps/params. Future-proof: Monitor twikit updates. Not for production without proxies/VPN? (Not discussed.)