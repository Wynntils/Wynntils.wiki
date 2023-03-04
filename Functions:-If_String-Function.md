# If_String function

## Aliases

- IF_STR

## Description

Based on condition, returns the first values if comparison is true, otherwise return second value.

## Arguments

This function **requires** 3 arguments.

- condition (Boolean) -> The condition to be met.
- iftrue (String) -> The value which will be returned when the condition is true.
- iffalse (String) -> The value which will be returned when the condition is false.

## Schematics

```
IF_STRING(<condition>; <iftrue>; <iffalse>) -> (String)
```

## Example

```
IF_NUMBER(TRUE;"To be";"Or not to be") -> To be
```
