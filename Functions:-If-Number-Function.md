# If_Number function

## Aliases

- IF_NUM

## Description

Based on condition, returns the first values if comparison is true, otherwise return second value.

## Arguments

This function **requires** 3 arguments.

- condition (Boolean) -> The condition to be met.
- iftrue (Number) -> The value which will be returned when the condition is true.
- iffalse (Number) -> The value which will be returned when the condition is false.

## Schematics

```
IF_NUMBER(<condition>; <iftrue>; <iffalse>) -> (Number)
```

## Example

```
IF_NUMBER(TRUE;10;0) -> 10
```
