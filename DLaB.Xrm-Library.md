# Purpose
The DLaB.Xrm Library is full of tons of helpful extension methods and classes.  It is designed to be used anywhere you're referencing the Microsoft SDK dlls, so Plugins, Custom Workflow Activities, and external server code.

# Source Only Nuget Packages
Since IL Merging isn't technically supported by Microsoft, the code is available on NuGet as a [Source only Package](https://nikcodes.com/2013/10/23/packaging-source-code-with-nuget/).  If you truly want to make your own DLL, you'd need to add "DLAB_XRM" to the Conditional Compilation Symbols for the project.

# Namespaces
**Note:** For simplicity sake, This documentation will refer to namespaces without the potential source prefix.  So `Source.DLaB.Xrm` will just be listed as `DLaB.Xrm`

## DLaB.Xrm
The main part of the library, with code that is applicable anywhere.
* **ActivePropertyInfo\<T\> where T : Entity** and **LateBoundActivePropertyInfo**
  * Determines the Active Attribute info for the Entity. Includes the following information:
    * If the entity has the concept of being active (Some System Entities/activities don't have a clear concept of active/inactive).
    * **AttributeName** - The name of the active/inactive Attribute
    * **ActiveState** - The numerical value of active
    * **NotActiveState** - The numerical value of inactive
* **EntityHelper**
  * Utility class to get an Entity Type from a name, and visa-versa, and for determining Entity Id Attribute Name
* **ExtendedOrganizationService**
  * An IOrganizationService Wrapper that utilizes ExtendedOrganizationServiceSettings and an ITracingService to potentially log every request, timing it as well as parsing the queries into SQL
* **ExtendedTracingService**
  * An ITracingService that is guaranteed to not throw an exception.  Extremely helpful you have an error in your format string, rather than your plugin throwing an exception attempting to trace, it will just log that the format was incorrect
* **PrimaryFieldInfo**
  * Contains information about the given Primary Name Field for an Entity.  Includes the following information:
    * **AttributeName**
    * **MaximumLength**
    * **BaseAttributes** - the base attributes that make up the actual real name, so "firstname" and "lastname" for contact.
    * **ReadOnly** - whether the name field is [read only].
    * **IsAttributeOf** - If the name field is an is attribute of another entity, and therefor, not created via standard Early Bound Generation
* **QueryExpressionFactory / QuerySettings**
  * Class for helping to create `QueryExpressions` that allows for some defaults to be set, like return the active entities only.  Returns a `TypedQueryExpression`, making querying with `QueryExpressions` simpler/cleaner, since you can't create a `QueryExpression` for entity type "A", but then cast it in the `RetireveMultiple` to entity "B"

  


## DLaB.Xrm.Comparers
Contains a collection of classes that can compare different CRM Entities for equality.  This is most easily consumed using the `IsEqual` Extension methods in the `DLaB.Xrm` namespace, for the following types:
* ColumnSet
* FilterExpression
* PagingInfo
* QueryExpression

## DLaB.Xrm.Exceptions
* **EnumCaseUndefinedException\<TEnum\>**
  * An exception that is thrown when a switch statement has been defined for an Enum, but the actual value has not been defined as a case.
* **InvalidPluginStepRegistrationException**
  * The Exception that is thrown when a Pre/Post Image or attribute on the image isn't registered for the plugin
* **MissingAttributeException**
  * Thrown when an Entity is expected to contain an Attribute, but the attribute isn't found