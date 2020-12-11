A simple API that fetches player statistics from Ubisoft's Rainbow Six website. I tried to make the API as intuitive as possible; let me know if you have any questions/bugs.

# Important
All of the objects have methods that must be called **sequentially**. Each method builds upon the other's response. This means you have to put your code inside of an `async` function and use `await`. 

## Example
```js
   var newAccount = account.createAccount(email, password, platform); 
   async function print() { 
   var session1 = await session.createSession(newAccount).catch(e => { console.log(e) }); 
   let player = players.createPlayer('OryxGaming_'); 
   let response = await players.getPlayerInfo(player, session1).catch(e => { console.log(e) }); 
   let summary = await players.getPlayerRank(player, session1).catch(e => { console.log(e) }); 
   console.log(summary); 
}

print();
```