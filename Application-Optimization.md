# Table of Contents

- [What is application optimization?](#what-is-application-optimization-)
- [Why would you optimize your application?](#why-would-you-optimize-your-application-)
- [Sass](#sass)
- [Gulp](#gulp)
- [Parcel](#parcel)
- [Grunt](#grunt)

## What is application optimization?

To deliver a good web application for your customer, you want the customer to be able to go through the website quickly without waiting for a long time. There are several useful tools for this. This is called production optimization.
There are also a few basic things that you can apply such as:
1. Minification of resources refers to the process of removing unnecessary, redundant data from your HTML, CSS, and JavaScript that are not required to load. This includes eliminating code comments and formatting, white space characters, unused codes, newline characters, and so on.

2. Prevent broken links to files that don’t exist.
3. Remove Unnecessary Custom Fonts
4. Script type module in JS (type=”module”)
5. Code splitting (JS, CSS, and HTML can be split into smaller parts)


## Why would you optimize your application?

Depending on your device and it's spect, you can make your application quicker for different devices. Usually if you have an older device for example, with worse specs, you can feel the difference when a application is optimized and when it's not. If it's optimized it will most likely be quicker than when it's not.

Your application can also make a difference in bandwidth. This is more of an issue for financial purposes. If you have a larger bandwidth use, then your application will most likely cost more money, because you want users to be able to use your application, so you would need to pay more for more bandwidth.

In our application we are going to apply lazy loading. this means that the content of the site is loaded first and then the image. this makes the application slightly faster. By giving styling to the html tag the img has a fixed size and width. This prevents the content from jumping when it is loaded
We want to apply the sass tool. In the following headings we are going to explain what it is and why we are going to use it.


## Sass

### What is it?

Sass ('Syntactically awesome style sheets)  is a CSS preprocessor, which adds special features such as variables, nested rules and mixins into regular CSS.
#### CSS preprocessor
A CSS preprocessor is a scripting language that extends CSS by allowing developers to write code in one language and then compile it into CSS. Sass is now one of the most popular preprocessor and also user friendly.

### Why and how do you use it
SCSS (Sassy CSS): Uses the .scss file extension and is fully compliant with CSS syntax.
All you need to do is instead of putting .css put .scss

Just like other programming languages, Sass allows the use of variables that can store information you can use throughout your style sheet. For example, you can store a colour value in a variable at the top of the file, and then use this variable when setting the colour of your elements.
In css variables are written as var(--name) and in sass you only need to put the dollar sign in front of it and add the name "$name"


Written by: [Dave Dankwah](https://github.com/davidsd29)

## Gulp

* What is it?
* Why would you use it?
* How do you use it?

Written by: [Roshnie de Groen](https://github.com/rvdegroen)

## Parcel

**What is Parcel?**


**Why would you use Parcel?**

..........

Advantages of Parcel

1. No configuration needed.
2. Fast, everything is cached , so you never build the same code twice.
3. Minifying JS, CSS and HTML.
4. Optimization
5. Code splitting into bundle

   And many more!


**How do you use Parcel?**

For this project I focused on bundling css code into a dist folder. This is how I worked:

1. Downloaded Bundle and watched some YouTube video's about Bundle.
2. 
3.
4.
5.

Written by: [Vanessa Choe](https://github.com/VanessaChoe)

## Grunt

* What is it?
* Why would you use it?
* How do you use it?

Written by: [Ruben Finnerud](https://github.com/rubenfin)