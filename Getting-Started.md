## Install Nu-Get package
```shell
dotnet add package Detached.Mappers.EntityFramework
```
##### OR

```shell
Install-Package Detached.Mappers.EntityFramework
```

## Create your regular DbContext
Or use an existing one, no changes to the DbContext class are needed.
```cs
public class TestDbContext : DbContext
{
    public DbSet<User> Users { get; set; }
}
```
## Register and Configure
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

```shell
Install-Package Detached.Mappers.EntityFramework
```

## Create your regular DbContext
Or use an existing one, no changes to the DbContext class are needed.
```cs
public class TestDbContext : DbContext
{
    public DbSet<User> Users { get; set; }
}
```
## Register and Configure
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

##### OR

```

##### OR

Override OnConfiguring in the DbContext itself:

```cs
public class TestDbContext : DbContext
{
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
         optionsBuilder.UseDetached(mapperOptions => { });
    }
}
```

## Start mapping!
```cs
using Detached.Mappers.EntityFramework

public class MyService
{
   readonly TestDbContext _dbContext;

   public MyService(TestDbContext dbContext)
   {
       _dbContext = dbContext;
   }

   public async Task Execute()
   {
       await _dbContext.MapAsync<User>(new UserDTO { Id = 1, Name = "newUser" } );
       await _dbContext.SaveChangesAsync();
   }
}

```

