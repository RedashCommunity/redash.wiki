This is just starting out, so there's not much here yet.  Please add useful stuff here, or in separate pages, as makes sense. :smile:

## Environment variables Redash uses

Name | Type | Example | Purpose
-- | -- | -- | --
REDASH_QUERY_RESULTS_EXPIRED_TTL_ENABLED | boolean | "false" | Enables the TTL for query results, as per #61.  Example value `false`.
REDASH_QUERY_RESULTS_EXPIRED_TTL | integer | 86400 | The TTL value (in seconds) to use for the expiring query cache.  Example value