# Style Guide

## Naming

## Formatting

## File Layout

## Patterns

* Place calculation results before a method state for _Try patterns_:
```go
❌ func TryGet(variableName string) (bool, string) {}

✔️ func TryGet(variableName string) (string, bool) {}
```