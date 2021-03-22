# Coding Standards: (Java)
## camelCase: 
camelCase is a naming convention in which each word within a compound word is capitalized except for the first word. Software developers often use camelCase when writing source code. CamelCase is useful in programming since element names cannot contain spaces. The camelCase naming convention makes compound names more readable.
### For example: 
myOneMethod is easier to read than myonemethod.

## Sentence case: 
Sentence case is often used for the easy writing like when a programmer is typing any code he or she need not to think about the case he or she can easily convert any string to upper or lower case.
### For example: 
`String input1=” MY NAME IS MAX”`

`System.out.println (input1.toLowerCase ());`

`Output: My name is max.`

## Indentation
A new Java programmer must master the concept of "indentation" in Java. Indentation is used to make our code readable to other users, easier to edit, display how the braces match up and show the logic of the program in an organized fashion.
### For example:
`package exlcode;`

`public class IndentationExample {`


`public static void main(String[] args) {`


`if (true) {`

`System.out.println("True");`

`} else {`

`System.out.println("False");`

`}`

`if(true)`        
         
`System.out.println("True");`

`else`   

`System.out.println("False");`

`}`

`}`

## Reserved words
In Java, there are keywords that are reserved for the use of Java functions or other uses that cannot be identifiers like variables, classes and function names.
### For example:

`package exlcode;`

`public class ReservedWordsExample {`

`public static void main(String[] args) {`

`String exampleVariable = "George";`
    
`System.out.println("Hello World!");`

`System.out.println(exampleVariable);`

`}`

`}`

## Comments
A comment is denoted by // at the beginning of the line. Those two characters (//) and everything that follows on the one line are disregarded by the Java compiler. 
### For example:

`package exlcode;`

`public class CommentsExample {`

`/* Comment Block`

`You can write as much as you want inside the comment block`

`*/`

## Declaring Classes
Everything that a program accomplishes is outlined between the first brace and the final brace of the class. The line public static void main (String[] args) show where the program starts running.
### For example:
`package exlcode;`
 
`public class ClassExample {` 

`private static String exampleVariable;`

`public ClassExample(String exampleVariable){`
 
`this.exampleVariable = exampleVariable;`

`}`
## Methods
To the main method in the class, more methods that have other functions can exist in the project.
### For example:
`package exlcode;`

`public class MethodExample {`

`public static int exampleVariableOne = 5;`

`public static int exampleVariableTwo = 10;`

`public static void main(String[] args) {`
   
`System.out.println(add(exampleVariableOne, exampleVariableTwo));`

`}`

`public static int add(int parameterOne, int parameterTwo) {`

`return parameterOne + parameterTwo;`

`}`

`}`