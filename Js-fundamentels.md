
***

Basic Functies

function sum(x, y) {
    return x + y;
}

In dit voorbeeld:

Dit stukje code definieert een functie genaamd sum. Deze sum heeft twee parameters. In de return statement is er + aangegeven waardoor de twee parameters opgeteld worden.

In Javascript moet je een return statement meegeven, anders krijg je undefined terug. Ook zorgt het return statement ervoor dat je de functie stopt en sluit.



***


Strings

Door enkele of dubbele aanhalingstekens te gebruiken kun je een string maken in Javascript.
Er zit geen verschil in de aanhalingstekens.

Dit is het voorbeeld: 

"This is a string";
'This is another string!'

String property

De length property geeft de gehele lengte van de string terug

"Nice!".length;
 //5

Dit zijn er 5

let text = "Hello World";
text.length; // 11

Dit zijn 11 tekens de spatie word hier ook meegeteld.

***

Basic String methods

.toLowerCase()
"BLUE".toLowerCase(); // "blue";

Het geeft blue in lowercase terug

.toUpperCase()
Het geeft de uppercase terug

Bij deze methode geef je de de haakjes of parentheses () mee anders word de actie niet uitgevoerd

Gebruik de console.log om problemen mee om te lossen.

function sum(a, b) {
    console.log(a);
    console.log(a + b);
    return a + b;
}

// Sample usage
sum(1, 3);

***


Recap
* You can create strings with " or '
* .length is a property that gives you the length of a string
* .toUpperCase() is a function that converts the string to upper case
* .toLowerCase() is a function that converts the string to lower case
* parentheses () on function calls are required. .length is a property that is already pre-computed; therefore, it does not need parentheses.
* console.log(...) is used for debugging and is NOT a replacement for return.


***
