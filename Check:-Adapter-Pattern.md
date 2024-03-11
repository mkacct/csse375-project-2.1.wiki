* Name: `"adapterPattern"`
* Default: **Enabled**

## Configuration

| Name                    | Type       | Description                                                                                      |
|-------------------------|------------|--------------------------------------------------------------------------------------------------|
| `adapterClassNameRegex` | `String`   | Regular expression for adapter class names, to exempt from this check (default is `"Adapter$"`). |

## Description

For each adapter class (based on its name, in accordance with `adapterClassNameRegex`), generates a warning if the class does not implement an interface. Also generates a warning if an adapter class type is ever used as a field type, method return type, or method parameter type anywhere in the project.