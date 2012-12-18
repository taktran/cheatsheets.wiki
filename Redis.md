http://redis.io/commands

## Misc

    hget [key] [field]


List all keys

    keys *

Get the members of a set

    smembers [set]

To watch pubsub channels changing (note: need to `brew install watch` first)

    watch --interval=1 'redis-cli info | grep pubsub_channels'

## pubsub

    publish [channel] [message]
    subscribe [channel]