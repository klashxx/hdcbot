# hdcbot

A Twitter bot that ran in production from 2016 to 2017, operating two accounts: [@HijosDelCid](https://twitter.com/HijosDelCid) and [@ServicioPubES](https://twitter.com/ServicioPubES).

## How it worked

- **Python + [tweepy](https://www.tweepy.org/)** against the Twitter API.
- **Resident worker on Heroku** (`worker: python hdcbot.py --daemon --log=INFO`), not a cron script: a long-running daemon process.
- **Per-account YAML configuration** (`HijosDelCid.yml`, `ServicioPubES.yml`), so the same code drove both accounts.
- 72 commits and 38 deployments over its production life.

## Status

Archived as a historical piece. The Twitter API has changed beyond recognition since 2017, so the bot no longer runs; the code stays as a record of a small product operated in production.
