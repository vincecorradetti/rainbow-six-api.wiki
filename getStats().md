# Arguments

A player and session object.

# Functionality

It provides general stats such as highest MMR, current MMR, and kills of the current season. Realistically, it is the same as `getStatsBySeason`, except that it will only provide you with the current season's stats. If that's all you care about, use this one.

# Returns

A `promise`. If `fulfilled`, resolves the server's response.