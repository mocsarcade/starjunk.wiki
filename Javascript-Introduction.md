Javascript is easy to learn. Yeah, it might be a bit ugly, but it isn't difficult.

Here are 10 things you need to learn to begin writing in javascript. This assumes you already have an understanding of software engineering in some other programming language, such as java (or something java-like).

You can follow along by testing each of these commands in your browser, which is equipped with a javascript console. If you're using Chrome, you can open the console by hitting ``CTRL`` + ``SHIFT`` + ``J`` on Windows, or ``CMD`` + ``OPTION`` + ``J`` on Mac OS X.

![](http://i.imgur.com/Uahf91N.gif)

## 1. Comments are backslasses ##

    

## 1. There are only a few data types ##

There are only a few data types, and all of them are dynamically typed as ``var``.

```js
// "Objects" in Javascript are just like "maps" in Java
// or "dictionaries" in Python, and are really nothing
// more than key-value stores.

var object = { name: "Andrew", color: "#C00" }

console.log( object )         // Logs { name: "Andrew", color: "#C00" }

console.log( object.name )    // Logs "Andrew"
console.log( object.color )   // Logs "#C00"
```

```js
// Arrays are like objects, except the values are
// stored by an ordered numerical index, not a key.
// The index starts at zero.

var array = [ "a", "b", "c" ]

console.log( array )      // Logs [ "a", "b", "c" ]

console.log( array[0] )   // Logs "a"
console.log( array[1] )   // Logs "b"
console.log( array[2] )   // Logs "c"
```

```js
// Numbers can be both discrete integers, as
// well as continuous floats. Unlike java, numbers
// aren't separated into different data types with
// ints and floats and doubles and shorts and
// longs and whatever.

var number = 3.14159

// Strings are groups of characters in quotes.

var string = "Hello World!"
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