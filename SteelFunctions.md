## Audience

This guide is meant to educate both those new to programming, and those who just need to learn Steel style functions. Those of you who are already familiar with functions should skip to the section called Steel Functions. 

You should have read [Steel Variables](SteelVariables) and [Steel Expressions](SteelExpressions) before reading this. 

## Overview of Functions

A function is a named list of statements that perform some task. When we program, or script, we break big tasks down into smaller tasks. We might have a task that we need to do, and we need to do it several times and in several parts of our program. A beginner might work out the code that does what he or she needs and then copy and paste code every time they need it. But, this is inefficient and if you have a mistake in the code you have to fix it everywhere you copied it to. This is precisely what functions are for. Steel has some [functions built-in that you can use](SteelBIFs), and you can make your own as well. The great thing about a function is that once you have it defined, you no longer have to care or even remember how it works. It becomes a "black box" that performs tasks. Handy! 

## Calling Functions

Call
     When you need to use a function, you "call" it. 

Steel has a very useful built-in function called "println". This is short for "print line", and it refers to outputting a line of text to the console (aka command-line). In programming, "print" usually refers to outputting data, and nothing to do with printers that put ink on paper. "println" takes a string, like this: 
    
    println("Hello, World");
    

When you call a function, you write the name of the function, followed by the '(' then the parameters and then ')'. In this case, there is only one parameter, a single string which we define between quotation marks. 

Parameter
     Data that gets sent (passed) to the function when its called. 

**Under Construction**
