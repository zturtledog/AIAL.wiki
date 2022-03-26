# Loops

## for loops

example:

```ruby
    llp 23      ;initiate a loop that repeats the block 23 times
    :start
        cll print 'Hello, World!'
    :end
```

## infinate loops

an axample of a infinate loop is a common result of recursion

example:

```ruby
    def recursur      ;define the function
    :start
        run recursur  ;recursivly call the function
    :end
    run recursur      ;initialy call the function
```