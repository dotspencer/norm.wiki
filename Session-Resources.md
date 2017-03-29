https://github.com/expressjs/session

Session Store using MySQL: https://www.npmjs.com/package/express-mysql-session

### Option Explanations:

**saveUninitialized**

> Forces a session that is "uninitialized" to be saved to the store. A session is uninitialized when it is new but not modified. Choosing false is useful for implementing login sessions, reducing server storage usage, or complying with laws that require permission before setting a cookie. Choosing false will also help with race conditions where a client makes multiple parallel requests without a session.

I've selected `false` because this keeps the server from saving the session of any causal browser from being stored in the session store. Seems unnecessary when I don't have any type of shopping cart or data that needs to be saved for the random not-signed-in user.

One <kbd>gotcha</kbd> with using `saveUninitialized: false` is that if the `req.session` is not altered, the session ID will not be saved as a cookie to the browser. After modifying the session (ie `req.session.userID = 4`) the session cookie will be set and the session will be saved into the session store.