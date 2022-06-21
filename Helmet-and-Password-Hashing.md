# Table of Contents

- [title of whatever](#title-of-whatever)

## What is Helmet?

***

Helmet.js is a useful Node.js module that helps you secure HTTP headers returned by your Express apps. HTTP headers are an important part of the HTTP protocol, but are generally transparent from the end-user perspective. The headers provide important metadata about the HTTP request or response so the client (browser) and server can send additional information in a transaction.

Because the user doesn't see the HTTP headers, developers sometimes ignore them, but HTTP headers can leak sensitive information. So it's important to secure them and use them in a secure way.

A popular way Express apps leak information is through the X-Powered-By header. This header informs the browser which server vendor and version you’re using. By default, Express exposes the X-Powered-By header and leaks “Express” (usually without a version number). Hackers typically cross-reference this information with a list of publicly disclosed known vulnerabilities, which makes your app a prime target for easy exploits.

As you can see HTTP header shows which servor vendor we are using (Express)
![http header](https://github.com/rvdegroen/team-dishexchange/blob/gittest/static/images/uploads/--include.png)

Helmet can fix this with just one simple line of code:

`import helmet from "helmet";`

`// ...`

`app.use(helmet());`

After you've implemented this in your code, your HTTP headers will look like this:
![after helmet](https://github.com/rvdegroen/team-dishexchange/blob/gittest/static/images/uploads/after-helmet.png)

As you can see there is no more vunerable information being display, futhermore there are some more safety functions made for your users and you.
***

## What is Password hashing?

***


Sources: https://github.com/helmetjs/helmetm, https://www.oreilly.com/library/view/advanced-express-web/9781783282494/ch05s07.html, https://www.veracode.com/blog/secure-development/fasten-your-helmetjs-part-1-securing-your-express-http-headers#:~:text=Share%20this%20article%3A-,Helmet.,from%20the%20end%2Duser%20perspective.

