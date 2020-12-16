# Arguments

An [account object](https://github.com/vince1444/r6-api/wiki/createAccount()).

# Functionality

Creates a session that allows you to make requests to the stats' server. Required.

# startDate()

For the `getStatsByOperator()` function, Ubisoft requires you to add a start and end date so that it can pull stats from that date range.
The start date is where it will begin to look for operator stats. By default, I made it 2 months back from the current program execution date.
Change `let months = 2` to what you would like.

# endDate()

Similar to `startDate()`, but specifies the end of the date range you want to fetch statistics for. By default I made it one day, as that is what the Ubisoft does by default.
Change `let days = 1` to what you would like.

# Return

Returns a promise, and upon fulfillment resolves an object:
```js
var session = {
    //appId and spaceId are both static; they're just based off of Ubisoft's configs. Don't change these two
    appId: '3587dcbb-7f81-457c-9781-0e3f29f6f56a',
    spaceId: '5172a557-50b5-4665-b7db-e3f2e8c5041d',
    sessionId: 'someSessionId',
    token: 'someSessionTicket',
    startDate: startDate(),
    endDate: endDate(),
}
```