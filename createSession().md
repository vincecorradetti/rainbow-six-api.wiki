#Arguments

An account object

# Functionality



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
```