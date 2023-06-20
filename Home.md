This is just starting out, so there's not much here yet.

Please add useful stuff here, or in separate pages, as makes sense. :smile:

## Environment variables Redash uses

Name | Type | Example | Purpose
-- | -- | -- | --
REDASH_QUERY_RESULTS_EXPIRED_TTL_ENABLED | boolean string | "false" | Enables the TTL for query results, as per #61
REDASH_QUERY_RESULTS_EXPIRED_TTL | integer | 86400 | The TTL value (in seconds) to use for the expiring query cache


## More environment variables (work in progress)

*These are from https://github.com/RedashCommunity/redash/blob/d2ac24585142a19f82794564abb8539786b2d1ac/redash/settings/__init__.py*

Name | Type | Example | Purpose
-- | -- | -- | --
REDIS_URL | string | "redis://localhost:6379/0" | The connection string to use internally when connecting to Redis
REDASH_PROXIES_COUNT | integer | 1 | ???
REDASH_STATSD_HOST | string | "127.0.0.1" | When using StatsD, this is the address for connecting to it
REDASH_STATSD_PORT | integer | 8125 | When using StatsD, this is the port number to use
REDASH_STATSD_PREFIX | string | "redash" | When using StatsD, this is the prefix to use
REDASH_STATSD_USE_TAGS | boolean string | "false" | When using StatsD, whether or not to use tags
(work in progress) | ... | ... | ...