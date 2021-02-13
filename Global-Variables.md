## Example

```scilab
global counter
counter = 0

function checkForA()
    global counter
    // Do some stuff
    counter = counter + 1
endfunction

function checkForB()
    global counter
    // Do some stuff
    counter = counter + 3
endfunction

function printCounter()
    global counter
    disp(counter)
endfunction
```

## References
1. https://stackoverflow.com/questions/23366692/scilab-function-cant-acces-global-variable