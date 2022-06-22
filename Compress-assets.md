# Table of Contents

- [title of whatever](#title-of-whatever)

My topic is: Compress assets that get send to the client

# What is Compression of Assets?

Compression allows you to reduce the size of your application by removing unnecessary data in your application. You can use the compression middleware for Express or you can use a compression library. For now I'll talk about the compression middleware. 

Compression is a middleware and automatically reduces the size of assets contained in the HTTP response. This middleware uses zLib by default. You can use different options to compress your application further. I will explain these options later.

Source: http://expressjs.com/en/resources/middleware/compression.html

# Why Would you Use Compression?

The bigger your application is in size, the more memory it costs for your device. On bigger websites this can be an issue, because then you will also have to take the bandwidth into account. Bandwidth is the volume or the amount of data that can be sent over a connection. If you want your visitors to be able to use your application, your application needs to be able to handle it. You normally have to pay for a certain badwidth if you have a website on the internet. This means that if your application is smaller, then you can have a higher amount of max visitors on your websites and this is why you would want to use compression. 

source: https://www.verizon.com/info/definitions/bandwidth/

# How do you use Compression?

You basically only need a few lines in your project. Here below you can find the lines you will need in your code to compress your application. 

* `npm install compression` = to install compression
* `const compression = require('compression')` = to require compression in your project
* `app.use(compression({OPTIONS}))` = to use the compression middleware in your project (with or without options)

## Options for Compression

Like I said earlier, you have different options that you can use to compress your application further. 

http://expressjs.com/en/resources/middleware/compression.html

