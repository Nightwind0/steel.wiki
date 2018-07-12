# Steel Variables

# Introduction to Variables

A variable is a piece of data with a name. A number, a word, some text, or even more complex data. For now, let's just keep the discussion to numbers and text. Programmers often refer to text as "strings" because text can be thought of as a bunch of characters strung together. When dealing with numbers, we usually divide them into two types. Integers, such as 1, 12, 500, 0, -8 and so on, and real numbers (often called "floats" for "floating point numbers") such as 3.14, 9.5, -2.432 and so on. One more thing. We can also talk about a "boolean" variable, which is either the value "true" or the value "false". On, or off. That's all a boolean knows. 

Variables allow you to remember some data and give that data a name. 

Numbers, booleans and strings are called "scalar" variables to differentiate them from "arrays". Steel supports scalars and arrays. But more on arrays later. 

# Declaration

Variables in Steel must be declared. This tells the interpreter that you would like to work with some data, and you would like to give it a name. Scalars and arrays are both declared using the 'declare' or 'var' keywords (whichever you prefer, or mix and match!). Scalars are designated with the '$' prefix, and arrays with the '@' prefix. When declaring a variable, you can "initialize it" to a value so that it starts off it's life with some data in it. Uninitialized variables are considered to be 0, or the empty string (that is, "" ). Again, arrays are covered in more detail in another tutorial. 

**Remember that anything after // is considered a comment, and is ignored by the interpreter.** These comments are for clarity to help you understand each line of steel code. 

Declarations look like this: _(Incidentally, this coloring is meant for javascript and it thinks the '@' symbol is bad, thats why they are red like that)_
    
    var $x; // $x is unitialized (set to zero)
    declare $y = $x + 2; // $y is initialized to $x (zero) plus 2. Its value is now 2.
    declare @array; // @array has zero elements
    declare @fib = array(1,1,2,3,5,8,13,21); // this array is filled with the start of the fibonacci sequence
    declare $foo = "Hello"; // a string
    const $pi = 3.14159; // this is a constant
    

Unlike some scripting languages, steel supports constants. A constant is just like a variable except that once it is declared, you can't modify it. You can't assign to it. You can't use += or -= or *= or any kind of assignment on a constant. Once its declared, thats it. **Arrays can't be declared constant.** Why not? Because I said so. 

**Constant**
     a constant is a scalar that cannot be modified. 

## Assignment

Once you have a variable, you need to assign it a value. Unless it is constant, you can change its value by re-assigning it as much as you want. Assignment is done with the equals sign '=' 
    
    declare $x;
    $x = 12; // Assignment to an "immediate" value (one that you type directly in to the script)
    $x = $x * 2; // Now $x has the value of 24, because we set it to 2 * its original value of 12.
    
    $x *= 2; // Another way of writing that! (don't worry about this for now if it is confusing)
    

## Scope

When a variable is declared, it is considered in "scope" until the end of a statement list. A statement list is code that falls between a '{' and a '}'. As soon as the statement list ends, the variable is "out of scope" and can no longer be referenced. For those C/C++ programmers, this is roughly equivalent to "auto" variables in C and C++ , which, incidentally, are the default type of variable, and you almost never see the keyword auto being used in those languages. In other words, if you are a C or C++ programmer, scoping in steel is just like what you're used to. Actually its the same as basically every language that I've ever used. 

Example of variable scope: 
    
    declare $x = 1.22;
    {
       declare $y = 5;
    }
    println ( $x ) ; // Print (output) the value of $x to the screen.
    println ( $y ) ; // Error! $y is no longer in scope! Do you see why?
    

Advanced example of scope: 
    
    declare $x = 88.9;
    $x = $x * 4; // Fine, $x is in scope.
    if ( $x > 1 ) // Always true, hopefully!
    {
        declare $y = $x * 11.5; // This is fine, $x is in scope
    }
    println ( $x ); // Fine, $x is still in scope.
    println ( $y ); // ERROR! $y went out of scope!!!
    

**println:** Don't worry about "println" for now. Just know that it takes whatever is between '(' and ')' and writes it to the console (aka screen). It is short for "print line", and for programmers, "printing" traditionally has nothing to do with printers, rather, it refers to output in the terminal/console/command-line. 

Another point to consider regarding scope is "shadowing", which is when you have two variables of the same name, but at different levels of scope. You cannot have two variables of the same name within the same scope level, but you may declare a variable with the same name at a different scope level. For example: 
    
    declare $x = 10;
    if ( $x < 100 ) // We know it is... 
    {
        declare $x = 12; // This is okay because we are in a different scope level
        println( $x ); // Outputs the number 12, not 10.
    }
    println ( $x ) ; // Outputs the number 10.
    declare $x; // ERROR: We already have a variable named $x in this scope level. 
    

## Type Promotion

If you have a real number like 3.14 and you multiply it by an integer such as 2, you would expect the answer to be 6.28, which is another real value, wouldn't you? So, consider this example: 
    
    declare $x = 2; // An integer
    $x = $x * 3.14; 
    println ( $x ); 
    

What should get written out? The answer is, of course, 6.28. $x started life as an integer, but when we multiplied it by a real number, it was "promoted" to a real! If it weren't for promotion, then $x would have stayed an integer and the answer would have been just 6, which isn't what we'd expect. However, consider the opposite: 
    
    declare $x = 3.14; // a familiar looking real number
    $x = $x * 2; // We could also write that $x *= 2; for shorthand.
    println ( $x ); 
    

Now what gets written out? Did $x get "demoted" to an integer when we multiplied it by an integer (2)? No! We never automatically demote values. Instead, we considered the 2 to be a real value (2.0) and we get the answer we expect, which is 6.28. In effect, we automatically promoted the 2 into a real (2.0). 

Here are the rankings of variable types: **boolean -&gt; integer -&gt; real -&gt; string**

The reason why anything can be promoted to a string is because what is 5 plus Wednesday? It makes no sense in mathematical terms. You have to consider it a string. The answer to "What is 5 plus Wednesday" is "5Wednesday". Any time you try to mix numbers and strings, strings win out. Even if your string is something like "12". If you know you have a string that contains a number and you want to multiply it, you have to use a conversion function (See below). You cannot multiply or divide or subtract with a string value as an "operand". 5 multiplied by "Hello" is invalid and results in an error. 

By the way, what does it mean to promote a boolean to an integer? Simple. False is 0, True is 1. 

Here is an in-depth description of promotion: 

Although there is only one type of scalar variable, a scalar value in steel is of a particular type, one of integer, real, boolean or string (text). (Actually there are secretly two more types that a scalar can be, but they are advanced topics that I will cover later). These values can be converted to other types. The rules for promotion come from a type priority. The lowest priority type is boolean, and the highest is string. The full priority list, starting with lowest is boolean -&gt; integer -&gt; real -&gt; string. For example, an integer can be automatically converted to a real value. Both integers and real values can be converted to a string value. These conversions happen automatically because value types are automatically promoted from lower to higher priority if the interpreter needs to promote them based on context. For example, the 'print' and 'println' functions both require their parameters to be string values, but you can pass in any scalar value and they will be automatically promoted to strings. The real value 0.182 will be promoted to the string "0.182", and the integer value 5 will be promoted to the string value "5" and so on. A true boolean value is interpreted as a one, and false is interpreted as a zero. When promoting a boolean to a string, it becomes either "TRUE" or "FALSE." 

Promotion also occurs in binary operations. 

**Binary Operation**
     an operation, such as addition, multiplication, but also "and" and "or", where there are two operands involved. 
**Operand**
     A value which is being operated on, such as the 1 and the 2 in the expression "1 + 2" 
**Operator**
     A symbol for a mathematical or logical operation, such as '+' for addition, or '*' for multiplication. 

## Conversion Functions

Although types will automatically be promoted to a higher priority type when needed, they will not be converted to a lower priority type, unless done explicitly. You must call special functions that are built in to the steel interpreter in order to convert to a lower priority type. 

You can convert a string to a real value using the "real" function. Example: 
    
    declare $x = "2.8";
    declare $y = $x * 6.8; // ERROR you cannot multiply a string by a real value
    declare $z = real($x) * 6.8; // Okay - the string has been converted down to a real. 
    

Another conversion function is called "integer" and it is used to convert a string or a real into an integer value. In the case of converting a real value into an integer, the real value is rounded down to the nearest integer, so 19.9999999999 will become 19. Example: 
    
    declare $real = 77.7;
    declare $x = integer($real) + 3;
    println($x); // Output is 80.
    

The same can be done to convert a string, such as "5" to the integer value of 5. There is no conversion function to convert to boolean, you should write your own logic for that instead. For example, ($x != 0) will convert the variable $x into a true boolean value unless it is equal to zero. 

* * *

[Steel]

[Steel Arrays](SteelArrays)

[Steel Flow](SteelFlow)

[Steel Functions](SteelFunctions)

Steel Advanced Topics?

[Steel Guessing Game](SteelGame)
