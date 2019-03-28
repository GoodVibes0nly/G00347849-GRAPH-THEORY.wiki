# REGULAR EXPRESSION MATCHER

## Brief Description:
This program will take a regular expression and a string given by the user and will try to match the given string to the regular expression.

## Requirement:
You must write a program in the Python programming language that can build a non-deterministic finite automaton (NFA) from a regular expression, and can use the NFA to check if the regular expression matches any given string of text.

## Research:
A lot of the research was conducted in the early stages of the project. I used the video tutorials [1] as a guide and to see how another person would tackle the problem. Another source of research I used was Russ Cox's article on regular expression Matching [2].

## What is a non-deterministic finite automaton (NFA)?
An NFA loops through a string of input symbols or characters. For each input symbol,
it transitions to a new state until all the characters of the string have been read.

## What is a Regular Expression?
A regular expression is a sequence of symbols and characters expressing a string or pattern to be searched for within a longer piece of text. For instance, there are special operators within regular expressions '.', '*', '|'. The '.' means to concatenate so for the regular expression a.b what it really means is "a followed by a b". The '*' is one of the repetition operators and for the regular expression  a* what it really means is "any number of a's".

## What are infix and postfix regular expressions?
An infix regular expression would look like **a.b.c*** which would mean an “a followed by a b followed by any number of c’s”.
Infix regular expressions are easy for us to understand but it takes a while for the computer to understand where to apply the operators as it has to scan from the left to the right of the regular expression.
The same infix regular expression converted to postfix would look like “**ab.c*.**”. This way is easier for the computer to understand and will be to use this postfix regular expression way faster than an infix regular expression.

## The approach I took:
•       I started off by coding up the shunting yard algorithm [1] to convert an infix regular expression to a postfix 
        regular expression.
•	After that I build small NFA’s to deal with parts of the regular expression given.
•	Used the small NFA’s to build a big NFA.
•	Used the matching algorithm using the big NFA I had created previously.

## REFERENCES
[1] https://web.microsoftstream.com/video/cfc9f4a2-d34f-4cde-afba-063797493a90

[2] https://swtch.com/~rsc/regexp/regexp1.html
