# Cll files

## standard library

## external librarys

### .cll files

cll or Callstack Library Link

this language links librarys to the files.

the 'using' keyword links librarys to the module
the 'package' keyword bundles files to the module

example:

```java
    using moj.jip
    package llp_32
```

## creating external librarys

external librarys are writen in json and js.

example:

```json
[
    {
        "name":"jip",
        "interperet":"(pram) => {console.error('jip: '+pram.join(', '))}"
    }
]
```

'interperet' must be a function