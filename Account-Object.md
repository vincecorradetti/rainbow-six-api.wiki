## Functionality
An object that sets your account credentials. Since Ubisoft requires you to provide a **valid** username and password to search up players, you must also provide one to the API. 

## Usage
Just supply the object with a **valid** email, password, and platform you wish to search players on by using the ```createAccount()``` function.

## Example:
```js
var myAccount = account.createAccount(myEmail, myPassword, 'uplay');
```