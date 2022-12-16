## Naming

### General

* Use `Create`, `Get`, `Delete`, and `Update` for database-related names, for the rest use `Add`, `Get`, `Remove`, and `Modify`

* Use REST naming [guidelines](https://restfulapi.net/resource-naming/) for HTTP endpoints

### Variables 

* Use descriptive variable names where possible, the only exception is small local scopes like helpers etc.:
```go
❌ s := GetSomething()

✔️ something := GetSomething()
```

* You _MAY_ use `result` as a variable name for a function output value

* You _MUST_ use plurals for collections
```go
❌ result := GetDocuments()

❌ document := GetDocuments()

✔️ results := GetDocuments()

✔️ documents := GetDocuments()
```

### Functions

* You _MUST_ use verbs in function names
```go
❌ func Something()

✔️ func DoSomething()
```

### Classes

* Use `Service` as a postfix for general classes if there is no special conditions

## Formatting

## File Layout

* You _MUST_ place one type pre a file

* Place functions alphabetically within their scopes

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

* Always specify a collection size at initialization where possible

* Place calculation results before a method state for _Try patterns_:
```go
❌ func TryGet(variableName string) (bool, string)

✔️ func TryGet(variableName string) (string, bool)
```