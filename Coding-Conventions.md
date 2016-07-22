Most multi-programmer projects have coding standards to keep them uniform. So we ask you to please follow the project coding conventions below, as well as fix violations when you see them:<br>

* The code should be clear, clean and intuitive enough that an outsider that does not know the project but does know the ideas behind it can understand it easily.

* Fix and clean code that you realize is messy, confusing, or ambiguous. If the re-organization is too time-consuming and the code is not broken, mark it with a // TODO tag and explain the issue with enough details that an outsider can understand it. 

* When introducing new functionality, re-organize the code as much as possible to re-use whatever old functionality overlaps with the new one, as opposed to duplicating functionality, or writing similar functionality. This takes more immediate time but improves the overall project by a lot.

* Do not hard-code class names in strings and comments, because they change and refactoring tools will usually fail to identify them. When referring to a class in a javadoc comment, always use the {@link ...} tag, and when adding a class name in a String, use:<br>

  ```java
  String message = "Object of class '" + SomeClass.class.getSimpleName() +
                 "' expected but was a " + object.getClass().getSimpleName() + " instead";
  ```

  instead of:<br>

  ```java
  String message = "Object of class 'SomeClass' expected but was a " + object.getClass().getSimpleName() + " instead";
  ```

  You may want to omit getSimpleName() if you need full class names.

* Code blocks (in `while` and `if` statements, for instance) should be surrounded by curly braces ({}), even if they are a single statement. This makes it easier to add and remove statements, since one does not need to be concerned with the braces. The initial curly brace should be at the end of the line preceding the block (e.g. `while (...) {`).

* `else` should be placed in a new line from the braces of the previous then block. The reason is that this form allows for quick commenting out of conditions and their blocks, for example:<br>

  ```java
  if (happy) {
    doHappyThings();
  }
  else if (kindOfHappy) {
    doSomewhatHappyThings();
  }
  else {
    cryALittle();
  }
  ```

  instead of:<br>

  ```java
  if (happy) {
    doHappyThings();
  } else if (kindOfHappy) {   // else in the same line as closing } !
    doSomewhatHappyThings();
  } else {                    // and here too !
    cryALittle();
  }
  ```

* Identifiers should have non-abbreviated names, even if that makes them long. The idea is that the reader knows what it means without having to look it up somewhere.

* The code should produce no compiler warnings when committed to the repository. This way, when a programmer gets a warning, they know it is something that really needs to be attended to.

* We use unit testing, so the code should be passing all tests when committed to the repository.

* There should not be much nesting in methods and method invocations. A method should ideally have a single loop at most. Arguments to methods should not be method invocations themselves; when that is needed, we can always create a local variable, which makes things less nested, with the added advantage of a name for that temporary result, which eases reading and debugging.

* The `return` statement should not be on a method invocation. When this presents itself, we should create a local variable with the result, typically named `result`. This is particularly useful during debugging, allowing us to see the value about to be returned.

* Most concepts should be interfaces; methods should have parameters of interface types, so they can be invoked even with future implementations of those interfaces. Usually there is a default implementation of an interface, which is prefixed by Default (for example, DefaultCacheMap for the interface CacheMap). If multiple implementations of an interface are likely to use the same code for some of their methods, an abstract implementation of the functionality is provided (for example, AbstractRefiner defines some common methods used by implementations of the Refiner interface).

* Use `LinkedHashMap` and `LinkedHashSet` rather than `HashMap` and `HashSet` whenever possible, as the former makes code more predictable and stable, but use interfaces Map and Set when defining return types, as well as types of variables and parameters.