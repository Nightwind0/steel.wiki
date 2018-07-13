# Steel Flow

Programming requires structuring the "flow" of execution by way of control structures. For example, you may want certain things to happen only under certain circumstances. Or, you may need something to happen repeatedly until some condition is met. 

# Conditionals

**Conditional**
     is an expression that evaluates to either true or false. Any non-zero value, including a string, is considered true. Any zero value is considered false. Needless to say, the keyword “true” is also true, and “false” is also false. 

Expressions can include “and” and “or” operators. The 'and' operator can be spelled and or &amp;&amp;. The 'or' operator can be spelled or or `||`. Any number of sub-expressions can be and'ed or or'ed together to form logical expressions. 

## If statements

If statements allow you to execute code only if conditions are met. 

_if ( conditional ) statement_

conditional can be any expression, and statement can be any statement, including a compound statement (That is, many statements enclosed in curly brackets { and }). 

statement will only be executed if conditional is evaluated to true. 
    
    declare $x = 8 * 3;
    if ( $x > 10 )
    {
        println("$x > 10");
    }
    if ( true )
    {
        println("This will always execute.");
        if ($x <100 and $x > 100)
        {
            println("This won't.");
        }
    }
    

Else clauses: An 'else' will execute if the conditional evaluates to false. 
    
    // is $x even? (divide by 2 and if remainder is 0, then its even!)
    if ( $x % 2 == 0 )
    {
       println("$x is even");
    }
    else
    {
       println("$x is odd");
    }
    

Finally, we have “else if”. You can have as many else ifs as you want, but only one plain “else”. 

This is a contrived and pointless example. All it does is determine whether $x is greater than 1000, and if not, whether its bigger than 100, then 50, then all other possibilities. 
    
    if ( $x > 1000 )
    {
        println("$x is larger than 1000");
    }
    else if ( $x > 100)
    {
        println("$x is less than 1000, but more than 100");
    }
    else if ( $x > 50 )
    {
        println("$x is less than 1000, but more than 50");
    }
    else
    {
        println("$x is smaller than 50.");
    }
    

# While loops

A while loop operates just like in other programming languages. They allow you to repeat one or more statements while some condition is evaluated as true. The syntax is as follows: 

_while ( condition) statement_

statement can be a simple or compound statement. statement will execute as long as condition evaluates to true, unless a break is encountered. A break will cause the while statement to stop executing regardless of condition. 

This contrived and useless example iterates over the fibonacci array until it finds a value &gt;= 8, and prints the value. 
    
    declare @array = array(1,1,2,3,5,8,13,21,34);
    declare $i = 0;
    while(@array[$i] < 8)
    {
        println(@array[$i]); 
        $i++;
    }
    

### break

Here is a demonstration of using the 'break' statement to get out of a while condition early. 

All this does is create a random number and assign it to $foo, then prints the value, unless the value is zero, in which case it breaks out of the loop and its done. 
    
    while(true)
    {
        declare $foo = math::rand() % 100; // Random number between 0 and 100
        if($foo == 0)
            break; // Let's get out of this while loop!
        println("$foo is {$foo}, still not Zero!"); // Don't worry about the weird {$foo} for now.
    }
    

## Foreach

The 'foreach' keyword makes a common loop type easy. That loop type is looping over an array. Of course you can loop over an array using a for loop, as you would in C++ or Java, or even with a while loop if you wanted, but the foreach makes it easy. The syntax is this 

_foreach (declaration) in array statements_

As usual, statements can be one statement, or a compound statement using { and }. declaration allows you to declare an “iterator”, a variable that will take on the value of the next element in the array as the foreach executes. You don't have to declare a new variable there. You can also use an existing variable declared previously. 

Here is a simple one that prints out our fibonacci array. 
    
    declare @array = array(1,1,2,3,5,8,13,21,34);
    foreach (declare $i) in @array
    {
        println($i);
    }
    

break and continue work in the foreach as well. 

Just for fun, here is a super-short version of the same 
    
    foreach (declare $i) in array(1,1,2,3,5,8,13,21,34) println($i);
    

## Switch statements

A switch statement is kind of like an alternative to a bunch of if / else if statements. What some would call an “else cascade”. It is useful if you have a single variable or expression with several possible values it might be. 

The syntax is confusing to write out so I'll just dive into an example. 
    
    switch ($x) {
    case 0: println("$x is zero");
    break;
    case 8: println("$x is eight");
    break;
    case 12: println("$x is twelve");
    break;
    default:
    println("$x is something else.");
    }
    

I'm really bored of these examples, so, I think this is it for flow. 

* * *

[Steel]

[Steel Variables](SteelVariables)

[Steel Arrays](SteelArrays)

[Steel Flow](SteelFlow)

[Steel Functions](SteelFunctions)

Steel Advanced Topics?

[Steel Guessing Game](SteelGame)