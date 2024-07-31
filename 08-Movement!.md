To make our player move, we use a timer that gets called every 100 milliseconds:

`mainwin.after(100,timerupdate)`


and the function `timerupdate()` looks like this


```
def timerupdate():
       global x1,y1, player1alive
       if player1alive:
         x1 = x1 + dx1
         y1 = y1 + dy1
       if grid[x1][y1] == 1:  # collision with line
          player1alive = False
       drawdot(x1,y1,"blue")
       mainwin.after(100,timerupdate)
```

and we call `timerupdate()` just before `mainloop()` at the end of our program

```
    mainwin.after(100,timerupdate)
    mainwin.mainloop()
```


