# Before you start coding

Make sure you pull the latest changes from your branch:

`git pull`

From time to time, pull the latest changes from master:

`git pull origin master`

**IMPORTANT:** _Check the software architecture documentation (class diagram, domain model, component diagram) so that the implementation matches the architecture and design patterns._

# While you're coding

* Keep coupling low. Each class should be self-contained and shouldn't rely too much on other classes.

* Keep cohesion high. All the methods of a given class should be related and make sense together.

* A function should not exceed the length of the computer screen (within reason)

# Code style

Functions should be written with the following style:

```
public void exampleFunction()
{
    // do something
}
```