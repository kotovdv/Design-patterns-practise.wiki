# **Single responsibility principle** 

_A class should have only one reason to change._ 

Let's say we have a class, which has two responsibilities:

* **First**. It knows how to perform financial data calculation.
* **Second**. It knows how to communicate with database directly to fetch/update financial data. 

And as it was said in the headline, it also has multiple reasons to change.

* For the **first** point - class will change if the calculation logic changes.
* For the **second** point - class will change if underlying DB schema changes, or if we want to migrate to another ORM and so on...

So why is that bad?

Changes made in the code for one responsibility will enforce us to test the code for another one. Because the code for both of responsibilities is located in the same place we can't guarantee that new changes will not break anything somewhere else in the class. 

Database specific changes enforce us to test calculation logic and vice versa which is design smell.

Best way to avoid this is to separate these responsibilities into two different classes with their own responsibilities. Doing so will allow us to modify and test these responsibilities separately.

