We can easily test for keyboard input with tkinter

First bind the keyboard input to a function that we call `mykey()`

`mainwin.bind("<Key>", mykey)`

and then define the function `mkey()`

    def mykey(event):
       global dx1, dy1, dx2, dy2
       if event.char == "w":
         dy1 = -1
         dx1 = 0
       if event.char == "d":
         dy1 = 0
         dx1 = 1
       if event.char == "a":
         dy1 = 0
         dx1 = -1
       if event.char == "s":
         dy1 = 1
         dx1 = 0