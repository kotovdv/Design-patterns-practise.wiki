![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/template_method.png)

# Overall information
Behavioral pattern

Defines the skeleton of an algorithm within some **AbstractClass**. As it can be seen from the UML diagram above, **AbstractClass** has one public method called **templateMethod()**, which calls **method1()** and **method2()**. These methods are going to be implemented later in subclasses, but order of their execution and the way how they are called is predetermined inside of a template method (so-called skeleton).


***

_Advantages_:

`+` Favors code reusage, since global algorithm is already defined inside of an **AbstractClass** (might be declared as final to ensure it's immutability), and subclasses will only have to implement certain algorithm steps.


***

# Project example: 

At this project we have the following model:

Abstract class **TextAnalyzer** which has a template method **analyzeText(text : String) : Report**. This method performs some analysis on text, that is given to **analyzeText** method and produces some abstract **Report**, which contains information about text, that was analyzed, words count and words frequency.

Besides **templateMethod** itself, it also has two abstract methods:

* **filterWords(words : Collection<String>): Collection<String>** - returns filtered collection

* **countWordsFrequency(words : Collection<String) :Map<String,Long>** - returns information about words frequency

These methods are parts of **templateMethod** flow. Each subclass of **TextAnalyzer** will provide their own implementation for these methods.  

As an example i've made a subclass called **AlphabeticalTextAnalyzer** which implements these two methods in the following manner:

* **filterWords** - removes any non-character symbols from the words (Words that consisted solely from the non-character symbols are not copied into filtered collection).

* **countWordsFrequency** - case-insensitively counts each word's frequency 
