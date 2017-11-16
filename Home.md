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
Even though number of arguments and parameters are in general dependend , in Javascript there is an object called [_**arguments**_](https://www.w3schools.com/js/js_function_parameters.asp) which should be able to give a function
the ability to take indeterminate number of arguments. As the folllowing example should show: 

STILL IN WORK!!!
