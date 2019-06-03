# Value Object

In computer science, a value object is a small object that represents a simple entity whose equality is not based on identity: i.e. two value objects are equal when they have the same value, not necessarily being the same object.[1][2]

Examples of value objects are objects representing an amount of money or a date range.

Being small, one can have multiple copies of the same value object that represent the same entity: it is often simpler to create a new object rather than rely on a single instance and use references to it.[2]

Value objects should be immutable:[3] this is required for the implicit contract that two value objects created equal, should remain equal. It is also useful for value objects to be immutable, as client code cannot put the value object in an invalid state or introduce buggy behaviour after instantiation.[4]

Value objects are among the building blocks of DDD. (Wiki)

https://en.wikipedia.org/wiki/Value_object

https://martinfowler.com/bliki/ValueObject.html

## In this project:

https://github.com/anhchienhoang/sf4-cqrs-es-demo/blob/master/src/SfCQRSDemo/Model/Product/ImageId.php

https://github.com/anhchienhoang/sf4-cqrs-es-demo/blob/master/src/SfCQRSDemo/Model/Product/ProductId.php