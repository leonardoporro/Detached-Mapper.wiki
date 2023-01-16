A DTO (Data Transfer Object) is an object designed to carry data. Usually DTOs are plain classes with data properties and no methods or calls, other than annotations or small routines related to serialization or validation.

In the scope of this library a DTO can be the same [entity](https://github.com/leonardoporro/Detached-Mapper/wiki/Entities) being mapped, or a regular class with a subset of the original entity properties, or an anonymous class, or a dictionary or JSON.

[Entities as DTOs](https://github.com/leonardoporro/Detached-Mapper/wiki/Entities-as-DTOs) may work for some scenarios, but it's not the best approach for all cases.

Also, more types can be added using [extensions]().

The main goal of the library is to make easy to handle and map DTOs and set the right entity state so developers can focus on business logic.


