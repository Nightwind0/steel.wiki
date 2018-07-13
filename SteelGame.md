# A True Tutorial

## Audience

This is intended for people new to programming. If you are already a programmer in a language like C, C++, Java, Perl, Javascript and many others, you probably don't need this tutorial, it should be enough to refer to my documentation on Steel syntax, where you will find that its very similar to javascript or perl, but simplified. 

## Introduction to Programming in Steel

A program can be defined as a list of statements. Not unlike the instructions in a recipe. Steel borrows from C and Javascript (which itself borrows from C). In steel, as in C, statements conclude with a semi-colon (;), and, in general, white space (spaces, tabs, return) doesn't matter very much, so you are free to put more than one statement on a line so long as they are separated by semi-colons. I recommend at least for starters that you do not. However, the entirety of a program isn't just for the interpreter (The program that runs the script), some of it is for us humans. That part is called "comments", and they are human readable notes that you can insert in your programs. In steel, as in C++ and Javascript, to write a comment you write two slashes //, and the rest of that line of code is ignored by the interpreter. It's for human eyes only ;-) 

I recommend you read my tutorial on variables before this one. You can find it here [Steel Variables](SteelVariables). 

## A Simple Game

Instead of describing the language, let me show you how to use it. 

Let's walk you through creating a simple console / command-line based game in steel. Usually you would use steel within the context of a C++ program but you can certainly use it stand-alone to make simple scripts on the command-line. To be honest you are probably better off using something like Python, Ruby or Perl if you want to do command-line scripting, but, it's the easiest way that I can show how to actually get something accomplished in Steel for new programmers. 

## Rules

The game is going to be a simple guessing game. The computer randomly thinks of a number from 1 to 20, and the player has to guess that number in three tries. When you make a guess, the computer tells you if the number it's thinking of is lower or higher than your guess. Incidentally by learning this game I am tricking you into learning the groundwork for advanced concept called a _binary search_ here. Sucker. 

## Getting Started

First the computer has to think of a random number. How do we do that? Well, steel provides a way of getting a random number. It is a function called "math::rand()". Don't be scared by functions. 

Function:: 

> A named sequence of instructions for performing a particular task. These sequences are given a name, such as "print" or "math::rand" so you can refer to them. By the way, in steel, a "sequence of instructions" is also called a statement list. 

All you need to know is that when you "call" the function "math::rand()" it evaluates to a random number. You use it just like you would a variable. To better understand what I mean by "evaluate" and "call", for a moment let us say for arguments sake that the plus (+) symbol is a function. When you write 1 + 2 and get 3, you have "called" the plus "function" and it evaluated to 3. 

So, let's create a random number and assign it to a variable, shall we? 
    
    declare $number = math::rand();
    

There. Now we have a variable called $number and it holds a random number. But wait a minute! We don't want just ANY number! We want a number between 1 and 20, don't we? How can we achieve that? The answer is that we use an old trick used by programmers for decades. We can use 'modulo' (%). Modulo (%) is a binary operation that divides one number by another and evaluates to the remainder. What's a binary operation? EASY, its like +, -, multiply (*) or divide (/). Those are all binary operations (binary meaning they operate on TWO values, it has **nothing to do with the OTHER meaning of "binary"** that you are thinking of with the ones and zeroes. Got it?). 

Anyway don't worry about the math. The long and short of it is, if you take a random number and modulo it by 20, you get a number from 0 to 20. Like this: 
    
    declare $number = math::rand();
    $number = $number % 20; // % is the modulo operator
    

You see, the expression "$number % 20" evaluates to a number between 0 and 19, we then assign that value back to our variable, $number. I could have involved another variable to assign the result to. But why? I only need one variable so far, so why create more? 

But, uh oh! We didn't want a number from 0 to 19. We wanted from 1 to 20. How can we fix that? We add one! 
    
    declare $number = math::rand();
    $number = $number % 20 + 1;
    

There. Now I hope you can see why we will get a number from 1 to 20. If you don't understand the mathematics behind modulo, don't worry. Now, I'm being a little more verbose with my code than I need to be, in order to help you along step by step. But, really there is no reason for that 2nd line of code. I can move the math up into the initialization of the variable like this: 
    
    declare $number = math::rand() % 20 + 1;
    

And I hope you're still on board. 

So, now we have our number from 1 to 20. 

## Inputting a guess

Next, we need to let our player make a guess. First we have to tell him or her what we want. We call this a prompt. We do that with print. In programming, "print" usually refers to writing to the console, not to a printer. For those of you who have seen me use "println" in other tutorials, I'm using "print" instead of "println" because I don't want a newline (Return) after my string. 

Here is the code that lets us prompt for a guess: 
    
    print("Please enter a guess (1-20): ");
    

Now our player will see "Please enter a guess: " in their console. The "print" function merely writes (outputs) text to the console. When we "call" the "print" function, it takes whatever is between '(' and ')' and writes that. Here we are supplying a literal string to write. Anything between a pair of quotation marks (") is considered a literal string. Ok? 

But now we need to know what their guess is. For that, we need another function. We need a function that lets the user type in an answer, and then let's us store that answer in a variable. We do this by "reading" from the console. When we get input from the console we call it "reading". Its the opposite of writing, you see. The function for reading from the console looks like this: 
    
    declare $guess = io::read($_IN);
    

I know, it's scary looking. Don't worry about it. Maybe I should make a new function for steel that makes reading from the console less scary looking. For now, just consider _"io::read($_IN)"_ as one single unit that means "read from the console". Don't get worried about the details yet. If you're curious, the "io" stands for "input &amp; output". If you're wondering why print is just print, and not "io::print" well... don't worry about it. If it makes you feel any better, there _is_ an _"io::write"_ that does the same thing. But "print" is easier, so can we just use that for now? Thank you. 

The main takewaway is that **io::read($_IN) is something that gets input typed into the console**

So we get input from the console and store that input in $guess. However, io::read($_IN) always gives us a string. In programming parlance, we say it "returns a string". Well, we don't want a string, we want an integer, right? Because we want a number between 1 and 20. Steel won't automatically convert a string to an integer (but it _will_ automatically go the other way around). We have to use another function now to convert our guess into an integer as follows: 
    
    $guess = integer($guess);
    

_integer_ is just a function that takes whatever is between '(' and ')' and converts it into an integer. By the way, if the player types in a bunch of garbage instead of a valid number, like, say "slakfdj", then _integer_ will return a zero. We could employ some logic here to check and see if they've typed in something weird, but, since 0 isn't even a valid guess, let's not worry about it for now. Later I will show you how to do that. 

### Checking conditions

Now that we have our guess, how does it compare with our number? Remember, according to our rules, we want to tell the player whether their guess was too low, or too high. In the situation where the guess is too low, we do one thing. If it's too high, we do something else. And, if the guess is correct, we have yet another possible outcome. What we need here are "if" statements. 

First, let's check to see if the guess is too low. 
    
    if ( $guess < $number )
    {
        print("Your guess was too low.");
    }
    

When we use an 'if' statement, we write 'if', and then we write our condition surrounded by parentheses. That condition is what we're checking with the if. If that condition is true, then the statement list associated with the 'if' statement is executed. That is the code between { and }. Here, we only have one statement in our statement list, and it is the print. By convention, and to make code more readable, we like to indent the code within our statement lists. I have indented by hitting tab (which I have set to 4 spaces). If the condition is false, then nothing happens. By the way, you probably figured this out, but '&lt;' means less than. Remember the little alligator eats the bigger number. If you have trouble remembering the difference between &lt; and &gt;, you won't after you become a programmer. You use it so much. Also, '&lt;' is another binary operator! Because it operates on two values, the one on the left and the one on the right. Just like + does. Except that usually the binary operation + results in a number, but the binary operation with &lt; or &gt; results in a true or false (A boolean). So 1 + 2 evaluates to 3. 1 &lt; 2 evaluates to true. 

Ok, so now we've handled the case where their guess is too low. What if their guess is too high? We could do this: 
    
    if ( $guess < $number )
    {
        print("Your guess was too low.");
    }
    if ( $guess > $number )
    {
        print("Your guess was too high.");
    }
    

This is fine, but there is a better way to do it. When we use an 'if' statement, it can have any number of 'else if' statements attached to it, to handle the case where the first 'if' condition is false. We can use this to check more conditions. The difference between using two if's and using an if and an else if, is that with if and else if, only one can get executed. In our example, thats the case either way, but I wanted to point it out. It'll make more sense later. 
    
    if ( $guess < $number )
    {
        print("Your guess was too low.");
    }
    else if( $guess > $number )
    {
        print("Your guess was too high.");
    }
    

This is the proper way to construct it. However, there is one more possibility, is there not? The player could have guessed correctly! We _could_ construct another 'if' statement to check for that, or, we could use an 'else' clause. With the 'if'/'else if' that we currently have, we can use 'else' to execute if neither case is true. If $guess isn't less than $number nor greater than $number, then it must be equal to $number, right? So, we can just use an 'else' clause as so: 
    
    if ( $guess < $number )
    {
        print("Your guess was too low.");
    }
    else if( $guess > $number )
    {
        print("Your guess was too high.");
    }
    else
    {
        print("You won!");
    }
    

You can think of that final "else" as "otherwise". So we have "If its one thing, do this. Else if its this other thing, do this... otherwise, do that". 

Great! Now we have a simple version of our game in which the player only gets one guess. It looks like this: 
    
    declare $number = math::rand() % 20 + 1;
    print("Please enter a guess (1-20): ");
    declare $guess = io::read($_IN);
    $guess = integer($guess);
    
    if ( $guess < $number )
    {
        println("Your guess was too low.");
    }
    else if( $guess > $number )
    {
        println("Your guess was too high.");
    }
    else
    {
        println("You won!");
    }
    

Great. If you write this into a file called, say, guess.steel, and you have steel installed you can run it with 
    
    steel guess.steel
    

And play it. 

Of course... it only gives you one guess. We need to fix this. 

### Looping

When you want to do something more than once in a program, you turn to loops. Doing something over and over again is what computers are great at! There are a couple of kinds of loops, but probably the easiest one to start with is a "while" loop. In theory you could do everything with "while" loops and never turn to any of the other kinds of loops. But, later you will probably want to use the other types. First, lets create a constant variable to say how many guesses the player gets. 
    
    const $guesses = 3; // Change it to another number for easier or harder games
    

A "constant" is just like a variable except that after it is declared, you can't modify it. $guesses is set to 3 and thats it. After that, you can't change it. This isn't to prevent cheating or anything like that, its just to help prevent mistakes. We don't want to accidentally change this number, and so declaring it "const" helps us avoid that mistake. It's good practice to make things "const" whenever you can. 

Now let's create a second variable that keeps track of how many guesses have been made. 
    
    declare $guess_count = 0;
    

Now we are ready for our "while" loop. It keeps looping while some condition is true! Hence the name. It will look something like this: 
    
    while($guess_count < $guesses)
    {
     // Do whatever is in here
    }
    

So, like our 'if' statement, the condition is between '(' and ')'. In fact, our while loop is very similar to our 'if' statement except that it keeps executing our statement list (The stuff between '{' and '}') as long as the condition is true. Be careful! This means that your condition has to eventually become false, or else you'll get stuck looping forever. This is called a "hang" or a "freeze". If you ever wondered why that happens, this is why. 

But, what do we want to do in our loop? The answer is, we want to ask for a guess, and then say whether the guess was too high, too low, or correct. We already know the code for that. We just put that code into the while loop like so: 
    
    
    while($guess_count < $guesses)
    {
        print("Please enter a guess (1-20): ");
        declare $guess = io::read($_IN);
        $guess = integer($guess);
        $guess_count = $guess_count + 1; // Don't forget to count their guesses!
    
        if ( $guess < $number )
        {
            println("Your guess was too low.");
        }
        else if( $guess > $number )
        {
            println("Your guess was too high.");
        }
        else
        {
            println("You won!");
        }
    
        
    }
    

There. Notice that I added one more line of code (statement). After they input a guess, I make sure to add one (increment) to the $guess_count. There is a shorthand for the same thing, which is this: 
    
    $guess_count++;
    

A "++" adds one to a variable. Incidentally this is where the name C++ comes from. It "adds one" to C. 

But, we have a bug. If you were to guess the number correctly on your first or second try, it would keep asking you to guess! That's wrong. When we win, we want to stop looping. We could set $guess_count to $guesses and that would do it, but there's a better way. There is a keyword that "breaks" out of the loop. It's called _break_. Let's add our break in: 
    
    
    while($guess_count < $guesses)
    {
        print("Please enter a guess (1-20): ");
        declare $guess = io::read($_IN);
        $guess = integer($guess);
        $guess_count = $guess_count + 1; // Don't forget to count their guesses!
    
        if ( $guess < $number )
        {
            println("Your guess was too low.");
        }
        else if( $guess > $number )
        {
            println("Your guess was too high.");
        }
        else
        {
            println("You won!");
            break; // Stop looping once we've won!
        }
    
        
    }
    

'break' isn't a function or anything. It's a "keyword" just like "if","else","while" and so on. 

We're almost done! But what if they use up all their guesses and they don't win? We have to detect that condition and give our player a message. We have to inform them of the bad news that they lost. How can we detect that? Well, the easiest way is to make a boolean variable and set it to false. Then, if they win, we can set it to true. See my guide on steel variables if you're unclear on a boolean variable.[Steel Variables](SteelVariables)

### Putting it all together

Here is our final steel script: 
    
    declare $number = math::rand() % 20 + 1;
    const $guesses = 3;
    declare $guess_count = 0;
    declare $player_won = false;
    while($guess_count < $guesses)
    {
        print("Please enter a guess (1-20): ");
        declare $guess = io::read($_IN);
        $guess = integer($guess);
        $guess_count = $guess_count + 1; // Don't forget to count their guesses!
    
        if ( $guess < $number )
        {
            println("Your guess was too low.");
        }
        else if( $guess > $number )
        {
            println("Your guess was too high.");
        }
        else
        {
            $player_won = true;
            println("You won!");
            break; // Stop looping once we've won!
        }    
    }
    
    if($player_won == false)
    {
        println("Sorry, you lost. I was thinking of {$number}");
    }
    
    
    

A couple of notes. The "==" binary operator is a test for equality. We don't use a single equals '=' because that means _assignment_. A rookie mistake is to mix those up. You don't want to accidentally write this: 
    
    if($player_won = false)
    

because that would assign "false" to $player_won. Forcing them to lose even if they won! Bad form! 

** Use == for checking equality, not = **

By the way this is true in many other programming languages as well. It's not a quirk of steel. 

Another note. Seasoned programmers don't write "if ( $player_won == false )" either. We would write it this way: 
    
    if (!$player_won)
    

That exclamation point doesn't mean you're excited. It means "not". In fact, in steel its equally valid to actually use the word "not" there, but most programmers are used to "!" meaning "not". You would read that statement as "If not $player_won". Its the same as "if ($player_one == false)", but its more programmer-y. Technically, "!" is a "unary" operator. Meaning, it operates on one value, the one on the right. As opposed to something like '+' which operates on the right and left values. Another technical note, the values in an operation are called operands. Whew! Too much vocab! 

Finally, in the string I print in case they lost, you'll notice I embed the variable $number right there in the string. That's a trick I first saw in Perl, and its called variable interpolation. Wow! More vocab. Basically, if you need to embed the value of a variable in a string, that's how you do it. 

### That's it

There. You made your first game in Steel. Enjoy! 

### Bugs

Please let me know of any errors above. 
