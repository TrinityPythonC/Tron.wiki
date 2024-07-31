We can easily test for keyboard input with tkinter

First bind the keyboard input to a function that we call `mykey()`

`mainwin.bind("<Key>", mykey)`

and define the function `mkey()`

https://github.com/TrinityPythonC/Tron/blob/e1179a0ffe1163ed04b88f55f2b79bb61b089b1a/tron.py#L29-L54


    def mykey(event):
       global dx1, dy1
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