## Naming

### General

* Use `Create`, `Get`, `Delete`, and `Update` for database-related names, for the rest use `Add`, `Get`, `Remove`, and `Modify`

* Use `One` postfix for returning of sole entities:
```go
entities := Get()

entity := GetOne(id)
```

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

### Packages

* You _must_ use full qualification for general cases for imports:
```go
package artists

imports (
❌   tokenModels "main/models/platforms/spotify/tokens"
✔️   tokenSpotifyPlatformModels "main/models/platforms/spotify/tokens"
)
```

* You _may_ omit full qualification for sole package entries like `enums`, `converters`, `data`, etc.:
```go
package artists

imports (
    "main/data" // ✔️

    "main/models/platforms/spotify/tokens" // ❌
    spotifyPlatformModels "main/models/platforms/spotify/"
)
```

* You _may_ use simplified qualification for nested packages:
```go
package spotify // main/models/platforms/spotify

imports (
❌   "main/models/artists"
✔️   "main/models/platforms/spotify/tokens"
)
```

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