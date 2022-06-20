In our project we have a log in and a registration so the user can log in and see the dishes they have entered. In this function we are using passport and session. But what is passport?

## What is passport?

Passport is authentication middleware for Node.js. It's Extremely flexible and modular, Passport can be unobtrusively dropped in to any Express-based web application.

## What's the use of passport?

By using passport you can verify the user. Of course, if a user does not exist, he/she cannot log in. But also random internet users cannot just go into the application without being logged in. You can only enter the application if you are logged in and not otherwise

## Configuration
To make the passport work you need a configuration. Here you basically explain what you want the passport to do for you.
In this file I compare the emails from the user with the entered email and the entered password with the hashed password in the database. If the data is not equal then the user gets the error message that can help him / her further on the road.

It is important that you give feedback to the customer because otherwise the customer does not know what he/she has done wrong.

## Table of Contents

- [title of whatever](#title-of-whatever)