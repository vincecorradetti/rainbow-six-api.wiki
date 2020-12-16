# Arguments

A player and session object.

# Functionality

Returns specific stats such as kills and deaths of each operator in the game. May take a second or two to process as it is quite a large request.

# genExpiration()

Generates a time range to cache the data from the request. By default I made it 1 hour. It should allow for faster requests for a single player. If you want more frequent player statistic updates, make it shorter; if you want faster server response times, make longer. It shouldn't be a crazy difference though.

# Return

Returns a `promise`. If `fulfilled`, resolves a large `JSON` of stats by each operator.