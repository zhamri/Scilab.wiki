## Function

syntax
```
function [output1,output2,...] = function_name (input1,input2,...)
    statement_1
    statement_2
    ...
    statement_n
endfunction
```

example
```
function y = tambah(a,b) 
    y = a + b;
endfunction

--> tambah(4,5)
 ans  =

   9.
```

Example function in another file (Contoh.sci)
```
function[y1,y2,y3] = fn2(x,y)
    y1 = x − y;
    y2 = x + y;
    y3 = y − x;
endfunction
```