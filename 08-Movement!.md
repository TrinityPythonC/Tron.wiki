To make our player move, we use a timer that gets called every 100 milliseconds:

`mainwin.after(100,timerupdate)`


and the function `timerupdate()` looks like this


    def timerupdate():
       global x1,x2,y1,y2, player1alive, player2alive
       if player1alive:
         x1 = x1 + dx1
         y1 = y1 + dy1
       if player2alive:
         x2 = x2 + dx2
         y2 = y2 + dy2
       if grid[x1][y1] == 1:
          player1alive = False
       if grid[x2][y2] == 1:
          player2alive = False
       drawdot(x1,y1,"blue")
       drawdot(x2,y2,"red")
       mainwin.after(100,timerupdate)

and we call `timerupdate()` just before `mainloop()` at the end of our program

    mainwin.after(100,timerupdate)
    mainwin.mainloop()


