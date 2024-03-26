* Name: `"parameterCount"`
* Default: **Enabled**

## Configuration

| Name               | Type  | Description                                                                                                                                               |
|--------------------|-------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `maxNumParameters` | `int` | Maximum number of parameters per method. A warning will be generated for each method exceeding this parameter count. If not present, the check will skip. |

## Description

Generates a warning if the number of parameters of any method is greater than a configured max value.