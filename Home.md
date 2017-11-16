# Welcome to the Javascript-variadic-functions-and-arguments- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript">project!</a></sub>

***

A function in Javascript could be constructed with different number of parameters:
```javascript
//One Parameter
function One(a)
{
    return a+a;
}

//Three Parameters
function Two(a,b,c)
{
    return a+b+c;
}

/*Checking the number of parameters in a function*/
One.length;//Outputs 1
Two.length;//Outputs 3
```
📕 The number of arguments that a function could accept is called **arity**. 

The following example should note that argument is not the same as parameter.
```javascript
//"a" and "b" are parameters
function anyFunction(a,b)
{
    retunr a + b;
}

var anyVariable = 2;

//The value "1" and "anyVariable" are arguments
anyFunction(1,anyVariable);
``` 
All the functions listed above have a fixed arity (in other words, they have fixed numbers of arguments they can take).

📕 Even though number of arguments and parameters are in general dependend , in Javascript there is an object called [_**arguments**_](https://www.w3schools.com/js/js_function_parameters.asp) which should be able to give a function
the ability to take indeterminate number of arguments. As the folllowing example should show:

```javascript 
function Concatenating()
{
    var concat = "";
    
    //"arguments" grants access to the function`s arguments    
    for(var i  = 0; i < arguments.length; i++)
    {	
        //Coverts the value in the list to type "string"
        concat += String(arguments[i]);
    }
	
    return concat;
}

//Outputs "42 hours"
Concatenating("4", 2, " hours");
```
In the listing above the function _**Concatenating**_ is called with three arguments even though 
it has no parameters. This is possible, because of the implicit local variable _**arguments**_
which should be usable in every javascript function.

📕 This kind of function is also known as [_variadic_ function](https://en.wikipedia.org/wiki/Variadic_function) 
or also known as [_variable-arity_ function](https://www.webopedia.com/TERM/A/arity.html). 



STILL IN WORK!!!
