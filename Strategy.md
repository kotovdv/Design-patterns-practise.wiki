![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/strategy.png)

# Overall information
Behavioral pattern

Allows to define family of alghorithms, encapsulating each one of them in stand alone classes, that implement one common interface. Appropriate alghorithm is selected based on client needs and then injected into some **Context** class, which operates with these strategies using their common **Strategy** interface. 

***

_Advantages_:

`+` Allows to interchange **Strategy** implementations in **Context** classes during runtime.

`+` Allows to introduce/remove  **Strategy** implementations without changing client's code, since client only knows about common **Strategy** interface and not concrete implementations.

***

# Project example: 

At this project we have the following model:


We have client's class - **WordCounter**. It's main responsibility is to read and count word's frequency at file, located at some **Path**.

To construct **WordCounter** instance we should pass it a **Tokenizer** implementation.

**Tokenizer** represents common **Strategy** interface over here. We have two concrete implementations of it:

* **FileTokenizer** - Reads whole file into memory while analyzing content.

* **StreamTokenizer** - Reads file's content via **InputStream** while analyzing content.

Depending on concrete file it might be better to stick either with one or another. (e.g. for a large file it might be better to use **StreamTokenizer** since it might not fit into allocated memory). 

Client is able to construct **WordCounter** instance with any **Tokenizer** implementation, depending on concrete case. Moreover, he can implement his own Tokenizer and use it withing **WordCounter** without changing **WordCounter**'s code at all.