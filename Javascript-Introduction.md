Javascript is easy to learn. Yeah, it might be a bit ugly, but it isn't difficult.

Here are 10 things you need to learn to begin writing in Javascript. This assumes you already have an understanding of software engineering in some other programming language, such as Java (or something java-like). Just remember that "[Java is to Javascript as car is to carpet](https://twitter.com/rachelappel/status/304282340170031104)"; they can be very very different.

You can follow along by testing each of these commands in your browser, which is equipped with a javascript console. If you're using Chrome, you can open the console by hitting ``CTRL`` + ``SHIFT`` + ``J`` on Windows, or ``CMD`` + ``OPTION`` + ``J`` on Mac OS X.

![](http://i.imgur.com/Uahf91N.gif)

## 1. You really don't have to relearn much. ##

```js
for(var i = 0; i < 10; i++) {
    console.log(i)
}

while(i < 10) {
    console.log(i)
    i++
}
```

for, while, if. return/throw. etc
comments. variable names limitations.

You'll need to learn that ``console.log`` is the new ``System.out.println``, but that's not too difficult to relearn.

## 2. All your variables are dynamically typed. ##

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

``js
var truth = true
var lie = false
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
## 3. Objects and arrays are composite data types ##

## 4. Functions are a first-class data-type ##

ie they're a data type too

## 5. Javascript will often fail quietly ##

When you wrote some bad code in Java, you would get all sorts of errors that would explain why your code is bad. But in Javascript, everything just stops working for no apparent reason. That's because Javascript is like your passive aggressive friend who would rather sulk than talk to you about why your hurt them.

If you try to access an index of an array that doesn't exist (``array[-1]``), it doesn't throw an error, but instead just returns ``undefined``, which will quietly mess up all your code. If you try to do bad math (``1 / "a"``), it doesn't throw an error, but returns ``NaN``, which means "not a number", and will quietly mess up all your code.

Even when Javascript *does* have an error to report, it only logs it to the console, so if you're not regularly checking your console while coding, you might miss a critical error. The error will likely include the line where the error was thrown.

## 5. Scope is dumb ##
## 6. Inheritance is dumb ##

## 8. Everything evaluates to true or false ##

## 9. Math.floor pi ceil etc ##

bangbang vs bang, ORs allows short-circuiting
interpreted, not compiled
Everything is an object?
everything i ssuper googleable

---------------------------------------------------

If you're interested in learning more about Javascript, I would highly recommend ["Javascript: The Good Parts"](http://www.amazon.com/dp/0596517742) by Douglas Crawford, the man who authored the programming language. It gives a much more detailed breakdown of the syntax. Also, it's really really short, so you can read through most of it in an afternoon.

![](http://blog.movereem.nl/images/javascript-the-good-parts-the-definitive-guide.jpg)