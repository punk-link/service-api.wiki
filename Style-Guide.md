## Naming

## Formatting

## File Layout

### Classes

|Class|
|-|
|Type definition|
|Init function|
|Constructors|
|Public methods|
|Private methods|
|Public functions|
|Private functions|
|Class-level fields|
|Constants|

## Patterns

* Place calculation results before a method state for _Try patterns_:
```go
❌ func TryGet(variableName string) (bool, string) {}

✔️ func TryGet(variableName string) (string, bool) {}
```