Finally, we add code for Player 2, which is just a copy of the code for Player 1

    player2alive = True
    x2 = 80 # player 2 x-location
    y2 = 50 # player 2 y-location
    dx2 = 0 # x2 speed
    dy2 = 1 # y2 speed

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
        if event.char == "i":
            dy2 = -1
            dx2 = 0
        if event.char == "l":
            dy2 = 0
            dx2 = 1
        if event.char == "j":
            dy2 = 0
            dx2 = -1
        if event.char == "k":
            dy2 = 1
            dx2 = 0

    def timerupdate():
        global x1,x2,y1,y2, player1alive, player2alive
        if player1alive:
          x1 = x1 + dx1
          y1 = y1 + dy1
        if player2alive:
          x2 = x2 + dx2
          y2 = y2 + dy2
        if grid[x1][y1] == 1:  # collision
           player1alive = False
        if grid[x2][y2] == 1:
           player2alive = False
        drawdot(x1,y1,"blue")
        drawdot(x2,y2,"red")
        mainwin.after(100,timerupdate)