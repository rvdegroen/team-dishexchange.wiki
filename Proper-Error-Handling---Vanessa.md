## What is Error Handling?

What is error handling? Every developer has errors while running their code. Errors can be handled automatically by running alternative code to accomplish the same task or by informing the user or developer about the error. Trying to avoid and fixing these errors, is called error handling. There are two types of errors every developer has to deal with. Programmer errors and genuine problems. 

**Programmer errors**

One of the errors you can struggle with is programmer errors. Examples of a programmer errors are
(voorbeeld)
..........
..........
..........
..........

**Genuine problems**

The second error is a genuine problem, like when 
(voorbeeld)
..........



The challenge is to handle thhese errors whitout creating other errors. Luckily, there are different ways to solve these errors with certain code. Let me explain each ways to you.

## Solving errors

In this project, I worked whit Node.js. Node.js is a templating language that you can use, to work with MongoDB. There are different ways in Node.js to solve errors, I will explain some of them: 

**Try/catch**

Try/Catch is a piece of code that you can use that handles errors for (a)synchronous operations.  Try defines a code block to run and catch defines a code block to handle any error.

Random example of try/catch:

        try {
        var name = ;
        } catch (error) { 
        console.log.error(error);
        }

**Async callback errors**

Next, how to handle errors for asynchronous operations? But first, what are asynchronous operations?  
Asynchronous operation ensures that if we perform an asynchronous operation at some point, the code will run after that operation and not wait for that asynchronous operation to complete.
An example of an asynchronous operation is an async funtion tot request some data from the database.

Errors that occur with asynchronous functions can be handled with callbacks. If there's an error in your asynchronous operation, you can call the callback function after an asynchronous operation is completed.

Example of a callback:

        function first() {
        console.log("HI");
        }

        function second() {
        console.log("BYE");
        }

        first();
        second();

**Throw** 

Throw defines a custom error and stops the program and execute a catch. Using the keyword 'throw' the action that is going on will stop in its tracks. This prevents more functions from running. This way it will prevent the risks of any further errors in your code. 

Example of throw:

       try
       {
         throw: "Error";
       }
       catch(

**What did I use?**

I used some of these code in this project, mainly the async callback because,


**Sources**

Sources: [https://stackify.com/node-js-error-handling/](https://stackify.com/node-js-error-handling/), [https://www.codegrip.tech/productivity/how-to-implement-complete-error-handling/](https://www.codegrip.tech/productivity/how-to-implement-complete-error-handling/) , [https://www.codegrip.tech/productivity/how-to-implement-complete-error-handling/](https://www.codegrip.tech/productivity/how-to-implement-complete-error-handling/) , [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)