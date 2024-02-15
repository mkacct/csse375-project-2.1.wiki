## Name

`"observerPattern"`

## Configuration

| Name                    | Type       | Description                                                                                      |
|-------------------------|------------|--------------------------------------------------------------------------------------------------|
| `obsInterface`               | `boolean`   | Specifies whether to check for interface subjects. Defaults to true.                  |
| `obsAbstract` | `boolean`   |  Specifies whether to check for abstract class subjects. Defaults to true.                      |
| `obsConcrete`   | `boolean` |   Specifies whether to check for patterns with only a concrete subject, and no abstract subject|

## Description
Iterates over every class, and checks to see if that class belongs to an observer pattern. Configuration parameters determine which \"versions\" of the observer pattern to use