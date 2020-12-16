# Too many requests
If you make too many requests with the api, Ubisoft will automatically place a 'cooldown' on your account. You'll likely get the error:
```js
Error: TypeError [ERR_HTTP_INVALID_HEADER_VALUE]: Invalid value "undefined" for header "
```
Just wait about 15 or so minutes before making another request. No way to get around it. If your code isn't working the first time, don't spam request the server; make sure your code seems functionally sound before making another request. I'll work on making errors more intuitive soon.