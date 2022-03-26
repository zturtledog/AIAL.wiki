# standard library    

## print

this is the simple print function of most languages

example: (helloworld.aial)
```ruby
    cll print "Hello, World!"
```

## set-input-call

this sets the callback function for when input is gained

```ruby
    cll set-input-call
    :start
        def inp ''           ;define holder var
        cll put-input inp    ;put the gained input into inp
        cll print $inp       ;print inp
    :end
    cll ask-input            ;ask the user for input
```

## ask-input

ask the user for input

## put-input

move the previus input into given varible.

```ruby
    def inp ''           ;define holder var
    cll put-input inp    ;put the gained input into inp
    cll print $inp       ;print inp
```

## exit
exit the program with given code

```ruby
    cll exit 0
```