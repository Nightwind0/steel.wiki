# Steel

## Overview

Steel was created to provide Stone Ring with the power and flexibility that a good game engine needs. The idea was that flexibility should be lent to as many game aspects as possible. So that, for example, items could be powered by scripts that could do just about anything, and therefore any item you might want could be created. The same goes for abilities, skills and spells. The same also goes for game events – such as talking or interacting with people and things. The steel scripting language created by Daniel Palm (thats me) meets all of these needs – and more! 

## General Usage

There is nothing in the steel language that is specific to Stone Ring. It is, in fact, a fully capable scripting language for any needs. In fact, included in the Stone Ring source is a standalone interpreter for steel, which you can use similar to the way you would , for example, perl or python or other scripted languages. It is not as powerful or flexible as perl or python, but it is simpler and easier to use for beginners, which was one of the goals in it's creation, such that anybody could create content for a game that uses the Stone Ring engine using it. 

## C++ Integration

One of steel's greatest powers is it's ability to easily integrate with any C++ project. Steel makes it easy to map steel functions to any C++ function or method. This means that, from within a steel script, you can call into the C++ environment. This is how it is used in the Stone Ring engine to accomplish things. It provides a number of functor classes which make it easy to hook up functions to most C++ methods, but functors can be made for just about any method or function that you want. Steel C++ Integration?

## Syntax

The syntax of steel borrows from other scripting languages like Javascript and perl, but it has a few unique aspects as well. For programmers in other scripting languages, learning steel should be a breeze. For users of C, C++ and Java and languages with a similar syntax, steel should be pretty easy as soon as you get used to it's data types. For non-programmers, my hope is that a short tutorial will make you into a productive steel scripter. Like perl, C, C++, Java and most other languages (but not python), steel is free-form, meaning you can use whatever coding and indtending style you want. 

Here's an example. I'm using this wiki's built-in syntax coloring thats intended for Javascript because the syntax is similar. 
    
    // This is a comment. It is just some text for the programmer to read, the interpreter ignores it
    function factorial(declare $n)
    {
       if($n <= 1) return $n;
       return $n * factorial ($n - 1);
    }
    declare $x = 8;
    declare $y = $x ^ 2; // $x to the power of two.
    declare $factorial = factorial ( $y );
    println ( "My factorial of {$y}  was  {$factorial}" ); 
    

## Documents

1\. [Steel Variables](SteelVariables)

2\. [Steel Arrays](SteelArrays)

3\. [Steel Flow](SteelFlow)

4\. [Steel Functions](SteelFunctions)

5\. Steel Advanced Topics?

## Tutorials

1\. [How to Get and Install Steel](SteelInstall)

2\. [A Simple Steel Game](SteelGame) Guide to writing a simple game, for people new to programming! 
