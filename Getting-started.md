## setting up a workspace

1. create a package.cll file
2. create a module folder
3. import libraries into module folder
4. create a .callorder file

## example
an example of a properly formatted helloworld program (note that this program can be written with just one file, and the -single_interperet cli flag)

package.cll:
```java
    package main 
```

.callorder:
```json
    [
        "main"
    ]
```

main.aial:
```ruby
    call print 'Hello, World'
```