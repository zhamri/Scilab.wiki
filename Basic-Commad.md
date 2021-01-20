## Basic Command

```
cls
exec('Gui_HelloWorld.sce', -1)
exec('/Users/zhamri/Documents/ScilabProject/Gui_HelloWorld.sce', -1)
```

Working with directory
```
--> pwd
 ans  =

  "/Users/zhamri/Documents/ScilabProject"

--> mkdir test1
 ans  =

   1.

--> ls
 ans  =

  "Gui_HelloWorld.sce"                          
  "data.txt"                                           
  "test1"                                                

--> cd test1
 ans  =

  "/Users/zhamri/Documents/ScilabProject/test1"
```

Clear variable(s)
```
--> x = 4
 x  = 

   4.

--> y = 5
 y  = 

   5.

--> z = 6
 z  = 

   6.

--> clear y

--> clear
```

Multiple assignments can be done by using the comma (,) operator. (;) operator will not display the result on screen.
```
--> x=1, y=2, z=3
 x  = 

   1.
 y  = 

   2.
 z  = 

   3.

--> x=1; y=2; z=3
 z  = 

   3.

--> x=1; y=2; z=3;
```