## Name

`"namingConventions"`

## Configuration

| Name                    | Type       | Description                                                                                      |
|-------------------------|------------|--------------------------------------------------------------------------------------------------|
| `package`               | `String`   | One of the NamingConvention values. The Convention to use.                    |
| `class` | `String`   |  No input defaults to standard convention. Invalid input defaults to ANY.                         |
| `interface`   | `String` |   |
| `abstract`   | `String` |     |
| `enum`   | `String` |     |
| `field`   | `String` |      |
| `method`   | `String` |   |
| `constant`   | `String` |     |
| `enumConstant`   | `String` |    |
| `localVar`   | `String` |      |
| `methodParam`   | `String` |     |
| `allowEmptyPackage`   | `boolean` |      Whether to allow empty package names, i.e. \"\". Defaults to false|
| `maxLength`   | `int` | Maximum length. -1 for no max. Defaults to -1    |

| NamingConvention values    |
|----------------------------|
| `lowercase` |
| `UPPERCASE` |
| `UPPER_CASE` |
| `lower_case` |
| `camelCase` |
| `PascalCase` |
| `ANY` |


## Description
Looks at all of the
* packages
* classes
* abstract classes
* interfaces
* enums
* fields
* methods
* constants (static final)
* Enum Constants
* local variables
* method Paramaters

and raises a warning if the name is more than `maxLength` long, and if the name violates the specified naming convention. 
