# Arguments

A player and session object.

# Functionality

It provides general stats such as highest MMR, current MMR, and kills of the current season. The server's response is nearly identical to the response of `getStatsBySeason`, except that it will only provide you the stats of the current season. If that's all you care about, use this one.

# Returns

A `promise`. If `fulfilled`, resolves the server's response.