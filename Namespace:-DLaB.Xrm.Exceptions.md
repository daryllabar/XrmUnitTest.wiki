Some exceptions to help simplify some come error scenarios.

* **EnumCaseUndefinedException\<TEnum\>**
  * An exception that is thrown when a switch statement has been defined for an Enum, but the actual value has not been defined as a case.
* **InvalidPluginStepRegistrationException**
  * The Exception that is thrown when a Pre/Post Image or attribute on the image isn't registered for the plugin
* **MissingAttributeException**
  * Thrown when an Entity is expected to contain an Attribute, but the attribute isn't found