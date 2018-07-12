## Array Overview

An array allows you to store any number of variables using only one name. Steel arrays grow and shrink as needed, and you don't need to worry about allocating or freeing memory. The variables stored in an array are called 'elements'. At least, that's what I am going to call them, and I invented this language. So, there. 

## Creating an Array

Declaring an array is much like declaring a scalar variable. If you know ahead of time how many elements will be in your array, you can specify that number. Or you can assign the array to a newly created array by using ' and ?' as you will see. Or, you can even leave the array uninitialized and add to it later. 

Elements inside it, numbered **0 through 7** (This is called zero-based indexing). Uh, but they won't have any interesting values because we haven't assigned them yet. We'll get to that. 

Now let's create an array with a set of elements already in it. 
    
    declare fib = [1,1,2,3,5,8,13]; 
    

If you're wondering what's with the fibonacci, its because I don't know what else to put in there. So, there you go. Between '[ and '] you can list as may values as you need, and they become an array. There's no reason why it has to be immediate values, you could have variables or other expressions in there. Lets show that, for fun: 
    
    declare array = [1,2,3,4,foo , bar, baz,12 + 9];
    

There, there's an array with all sorts of junk in it. Just to show you that you can do that. 

You could also create an array without initializing it with any elements, like this: 
    
    declare stuff;
    

Right now, stuff is completely empty. We can fix that. 

## Accessing array elements

So your array is full of elements. How can you access them? The answer is the subscript operator. Thats a fancy way of saying [ and ]. You just put the index of the element you want between [ and ]. This is not to be confused with the ' and ?' you use to create an array. They are different, they just happen to look the same. 
    
    declare array = [1,1,2,3,5,8,13,21]; // Array creation
    println ( array[5] ); // subscript operator. Will print 8
    

Do you see why it will print 8? Make sure you understand why. In this case, the "5th" (actually 6th) element in the array is 8. Remember, arrays are zero-based, meaning, the 0th element is what most people would call the 1st element. So, the number that appears between [ and ], and after the name of the array, is the element in the array. You can treat it as you would any other scalar. (Unless the array contains another array, but... thats another story). 

Incidentally if you try to access the "8th" (really 9th) element of that array, it's an error because that array only has 8 elements. You also can't access the -14th element because then the universe explodes. 
    
    declare array = [1,1,2,3,5,8,13,21];
    declare foo = array[6] * 2; // Subscript operator
    println(foo); // will print 16. (8 * 2)
    

So just like we have been using scalars like $x, you can use an array with a subscript just like any other scalar. 

## Manipulating an array

Besides accessing the elements that exist in your array, there are a few other things you will probably need to do. One is to determine how many events are in the array. You do this with the “len” function. 
    
    declare array = [1,1,2,3,5,8,13,21,34];
    println ( len(array) ); // prints 9 
    

so now you know. There are 9 elements in your array, numbered 0 through 8. 

Another common thing you will want to do is to add elements to your array after it's already been created. There are a few ways to do this. If you want to add an element to the "front" of your array (the beginning, in other words, make it the new 0th element), you can use "push". If you want to add to the "back" of the array (make it the new last element), you can use "pushb". If you want to append one array to another, you can use "+=" 
    
    declare array = [1,1,2,3,5,8,13,21,34];
    pushb array, 55;
    

Now the array has 10 elements, and looks like (1,1,2,3,5,8,13,21,34,55). 
    
    declare foo = 55 + 34;
    pushb array, foo;
    

Now it has 11 elements. But wait, what if you want to remove elements. You use “pop”. You “pop” elements from the front of the array, or "popb" from the back. 
    
    popb array;
    

Now we're back to 10 elements. But wait, theres more! Pop also evaluates to the element it “popped” from the array. This can come in handy. I'll let you figure out why for yourself. I promise, its useful. 
    
    declare popped = popb array;
    println ( popped ); // Contains 34. I think.
    

## Notes on Arrays

Arrays are great, but they don't play well with others. In terms of operators. You can add arrays together, and you can add a scalar on to an array (see above), but they won't substract, they won't multiply, they won't divide, and they sure as hell won't modulo. They also won't “promote” to any other type. An array is an array and thats final. 

If you have a variable and you're not sure it's an array or not, you can find out with the function is_array. It will return true if you pass it an array. 
    
    declare @array = [1,1,2,3,5,8,13,21,34];
    if(is_array(@array))
    {
        println("Yep");
    }
    declare $foo=1;
    if(not is_array($foo))
    {
        println("$foo is not an array");
    }
    
    if(is_array([5,4,2]))
    {
        println("This array literal is an array!");
    }
    

* * *

[Steel]

[Steel Variables](SteelVariables)

[Steel Flow](SteelFlow)

[Steel Functions](SteelFunctions)

Steel Advanced Topics?

[Steel Guessing Game](SteelGame)
