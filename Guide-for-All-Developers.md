> [Wiki](Home) ▸ **Guide for All Developers**

## Blogs

* [Hacker News](https://news.ycombinator.com/news) - Not technically a blog, but social news for software developers. Has taken the place of so many predecessors like [Slashdot](http://slashdot.org/)

## Reading

## Elaborated Concepts

### Technical Debt

One of the most important ideas when working on a project is the idea of `technical debt`. When you start coding on a project, you make decisions at certain points that will incur some revisiting at a later point in time. If you don't take the time after coding a certain feature, or before the code goes into production, and address these things, whether it be to optimize an algorithm that's slowing down a system, or writing a necessary test you skipped over, you pay the consequences, sometimes severely, later on.

* [Paying Down Your Technical Debt](http://blog.codinghorror.com/paying-down-your-technical-debt/) - An excellent blog post explaining the what and why of Technical Debt.

### Design by Contract

In [The Pragmatic Programmer](http://www.amazon.com/The-Pragmatic-Programmer-Journeyman-Master/dp/020161622X), Design by Contract, or DBC (not to be confused with Dev Bootcamp), discusses the importance of pre- and post-conditions.

> DBC is a software correctness methodology. It uses preconditions and postconditions to document (or programmatically assert) the change in state caused by a piece of a program. 
[Cunningham & Cunningham, Inc.](http://c2.com/cgi/wiki?DesignByContract)

* [One .NET developer's take on Design with Contracts](https://relentlessdevelopment.wordpress.com/tag/design-by-contract/)
* [Towards a Style of Contract Programming in PHP](http://blog.stuartherbert.com/php/2010/07/13/towards-a-style-of-contract-programming/)
* [DBC with PHP using assertions](http://www.terminally-incoherent.com/blog/2008/06/05/design-by-contract-in-php-with-assertions/)

### OO & OOD

#### SOLID Principles

[Wikipedia](http://en.wikipedia.org/wiki/SOLID_%28object-oriented_design%29)




#### Object Interfaces

From [Stack Overflow](http://stackoverflow.com/questions/2866987/what-is-the-definition-of-interface-in-object-oriented-programming):

> It is actually a concept of abstraction and encapsulation. For a given "box", it declares the "inputs" and "outputs" of that box. In the world of software, that usually means the operations that can be invoked on the box (along with arguments) and in some cases the return types of these operations.

> What it does not do is that it does not define what the semantics of these operations are, although it is commonplace (and very good practice) to document them in proximity to the declaration (e.g., via comments), or to pick good naming conventions. Nevertheless, there are no guarantees that these intentions would be followed.