Javascript is easy to learn. Yeah, it might be a bit ugly, but it isn't difficult.

Here are 10 things you need to learn to begin writing in Javascript. This assumes you already have an understanding of software engineering in some other programming language, such as Java (or something java-like). Just remember that "[Java is to Javascript as car is to carpet](https://twitter.com/rachelappel/status/304282340170031104)"; they can be very very different.

You can follow along by testing each of these commands in your browser, which is equipped with a javascript console. If you're using Chrome, you can open the console by hitting ``CTRL`` + ``SHIFT`` + ``J`` on Windows, or ``CMD`` + ``OPTION`` + ``J`` on Mac OS X.

![](http://i.imgur.com/Uahf91N.gif)

## 1. You can log to the console ##

When you need to debug your code, you'll need to log to the console, right?

```js
console.log("Hello World!")
```

## 1. There are only a handful of different data types ##

When coding in Javascript, all your variables are ``var``, not ``float`` or ``string`` or whatever. This is because everything is "dynamically typed" in Javascript, not "statically typed" like in Java. You don't have to declare the type of data when you initialize your variables. Instead, it'll internally change it's type to reflect what data you assign it. Cool, huh?

A variable can be assigned a few different types of data:

```js
// Numbers

var five = 5
var pi = 3.14159
var eight = 3 * 3 - 1

// Unlike Java, numbers aren't separated into
// different types for "shorts" or "longs" or
// "doubles" or whatever.
```

```js
// Strings

var string = "Hello World!"
```

```js
// Objects in Javascript are just like maps in Java
// or dictionaries in Python, and are really nothing
// more than complicated than a "key-value store".

var object = { name: "Andrew", color: "#C00" }

object.name // returns "Andrew"
object.color // returns "#C00"
```

```js
// Arrays are like objects, except the values are
// stored by an ordered numerical index, not a key.
// The index starts at zero.

var array = [ "a", "b", "c" ]

array[0] // returns "a"
array[1] // returns "b"
array[2] // returns "c"
```

## 2. Everything is an object ##

## 3. It will fail quietly ##

NaN, console.error, etc

## 4. Functions are "first-class" ##

ie they're a data type too

## 5. Scope is dumb ##
## 6. Inheritance is dumb ##
## 7. Not much new to learn ##

for, while, if. return/throw. etc
comments. variable names limitations.

## 8. Everything evaluates to true or false ##

## 9. Math.floor pi ceil etc ##

bangbang vs bang, ORs allows short-circuiting
interpreted, not compiled

If you're interested in learning more about Javascript, I would highly recommend ["Javascript: The Good Parts"](http://www.amazon.com/dp/0596517742) by Douglas Crawford, the man who authored the programming language. It gives a much more detailed breakdown of the syntax. Also, it's really really short, so you can read through most of it in an afternoon.

![](http://blog.movereem.nl/images/javascript-the-good-parts-the-definitive-guide.jpg)