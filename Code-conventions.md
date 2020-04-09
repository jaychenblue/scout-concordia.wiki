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

# Javadoc Standards

We have been using inline and signature level comments in order to help with the understanding of the code. 
We started using Javadoc standards later during Sprint 4. 
Please follow the following guidelines (https://developer.atlassian.com/server/confluence/javadoc-standards/)

### When to comment
- All classes must have a doc comment
- All public constants must have a doc comment
- All public methods must have a doc comment except:
* *  Methods that implement or override a method in an interface or superclass without adding any interesting behaviour beyond what is already documented for the overridden method
* * Trivial getters or setters

### Things you should comment
* Block comments should use ``/** */`` instead of ``/* */``
* Any side-effects of the method should be clear from the doc comment
* ``@param`` tags for each parameter, even if the content is trivial
* ``@returns`` tag for the return value, even if trivial
* What happens if any of the arguments supplied to the method are null (saying "Should never be null" in a ``{{@param}}`` is sufficient if the behaviour is undefined, but probably bad)
* Whether the method ever returns null, or if not, what it returns if there is no value
* ``@throws`` tags for all declared exceptions, describing the circumstances they are thrown
* ``@throws`` tags for any likely undeclared exceptions
* a ``@since`` tag for any interface, or interface method
* ``@see`` tags for other classes or methods that interact with the thing being documented in interesting ways, or for other ways to get the same information

### Javadoc standard comment examples
More examples can be found here: https://jsdoc.app/

**Documenting using @param tag** 
```````
/**
 * @param {string} somebody Somebody's name.
 */
public void sayHello(String somebody)
{
    System.out.println("Hello " + somebody);
}
```````

