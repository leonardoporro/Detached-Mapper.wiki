Replacing awesome products like [AutoMapper](https://automapper.org/) or [TinyMapper](http://tinymapper.net/) is not the goal of this library, however small plain class to class (i.e.: DTO to DTO) mapping can be done by accessing DbContext mapper or creating your own mapper instance.

##### Access DbContext mapper and call Map
[Profile]() key can be passed as a parameter to GetMapper method.
 
```csharp
dbContext.GetMapper().Map<SourceDTO, TargetDTO>(sourceDTO, targetDTO);
```
