#### Getting Started

###### Install Nu-Get package
```shell
Install-Package Detached.Mappers.EntityFramework -Version latest
```
###### Create your regular DbContext
```cs
public class TestDbContext : DbContext
{
    ...
}
```
###### Registering and Configuring
The library requires the registration of some internal services in the DbContext. 
On ASP.NET, this is usually configured in the DI container at the beggining (Startup.cs).

```cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddDbContext<MainDbContext>(cfg =>
    {
        ...
        cfg.UseDetached(mapperOptions => { });
    });
} 
```
OR
Override OnConfiguring in the DbContext itself:

```cs
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
     optionsBuilder.UseDetached(mapperOptions => { });
}
```
(don't do both at the same time) 


