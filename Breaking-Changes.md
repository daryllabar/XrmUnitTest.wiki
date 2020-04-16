Any time a breaking change will at least the minor number should be incremented.  Below is a list of breaking changes and the fixes required.

## 2.3.0.1
**DLaB.Xrm.Test.Builders.EntityBuilder** has been renamed to **DLaB.Xrm.Test.Builders.DLaBBuilder** and an extra generic parameter has been added.

Why?
The extra parameter was added to allow any base implementation to return the most derived class type in fluent methods.  Since this was a breaking change, it made sense to rename it as well so that any class inheriting it with the name EntityBuilder won't require a namespace to avoid name collisions.

Steps to resolve breaking changes
1. Any class that inherits from **DLaB.Xrm.Test.Builders.EntityBuilder<TEntity>** will now need to be updated to inherit from **DLaB.Xrm.Test.Builders.EntityBuilder<TEntity>**.  An extra type parameter that is defined as the type of the class itself must be added as well.
2. The TestSettings.EntityBuilder.ConfigureDerivedAssembly normally is set to the custom project specific **EntityBuilder<Entity>**.  If so, will need to be updated to a typed entity specific builder, or a new non self referencing EntityBuilder<Entity> will need to be created.  

Here are the before and after changes made:

**EntityBuilder.cs** - Or any class that would inherit from **DLaB.Xrm.Test.Builders.EntityBuilder<TEntity>**
``` C#
   public abstract class EntityBuilder<TEntity> : DLaB.Xrm.Test.Builders.EntityBuilder<TEntity> where TEntity : Entity
   {

   }
```

**ActionBuilder.cs** - Or any class that would inherit from a base **EntityBuilder<TEntity>**
```C#
public class AccountBuilder : EntityBuilder<Account>
{
   ...
}
```

***

**EntityBuilder.cs**
``` C#
    public abstract class EntityBuilder<TEntity, TBuilder> : DLaB.Xrm.Test.Builders.DLaBEntityBuilder<TEntity, TBuilder>
        where TBuilder : EntityBuilder<TEntity, TBuilder>
        where TEntity : Entity
    {

    }

    public abstract class EntityBuilder<TEntity> : EntityBuilder<TEntity, EntityBuilder<TEntity>>
        where TEntity : Entity
    {

    }
```

**ActionBuilder.cs**
```C#
public class AccountBuilder : EntityBuilder<Account, AccountBuilder>
{
   ...
}
```