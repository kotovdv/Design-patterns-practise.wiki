![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/command.png)

# Overall information
Behavioral pattern

Allows to encapsulate portion of work as an object, thus allowing us to queue, log or to postpone their execution.
On the UML diagram above we have the following classes:

* **Command** and **ConcreteCommand**  - interface, that is implemented responsible for encapsulating portion of work (e.g. method call with input parameters). Has **execute()** method which performs stored statements. Sometimes might have **rollback()** method, which tells how to undo actions, made by **execute()** call.

* **Receiver** - class, whose methods are invoked inside of a **Command**s. 

* **Invoker** - class, which holds **Command**s and at some point of time, calls their **execute()** methods.


***

_Advantages_:

`+` Allows to queue, postpone or to rerun code, which is stored inside of a **ConcreteCommand**. Such structure allows to decouple part of the code, that is responsible for knowing **how-to-do** things from the part, that knows **when-to-do** things.

***

# Project example: 

At this project we have the following model:

We have a **DrawingForm** class, which is basic **JavaFX** form with canvas element. 

**DrawingForm** allows us to do the following:

* **Drawing red squares** by clicking on left mouse key.
* **Drawing blue circles** by clicking right mouse key.
* **Undoing last action** - by clicking left arrow key.
* **Returning last undone action** - by clicking right arrow key.

**UserInputHandler** class is responsible for capturing these clicks and handling them accordingly. 

When valid mouse key is pressed, **UserInputHandler** produces one of the instances of **DrawingCommand**.

* **DrawRedRectangleCommand** is produced on LEFT mouse click.
* **DrawBlueCircleCommand** is produced on RIGHT mouse click.

Besides handling mouse/keyboard **UserInputHandler** also stores the Queue of already executed commands and the queue of commands that has to be executed. These two queues allows us to freely manipulate with the history of executed commands.
