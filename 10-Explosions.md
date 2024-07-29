    import random 
  
    def explosion(x,y):
        drawdot(x,y, "black")
        for i in range(100):
            ex = random.randint(-4,4)
            ey = random.randint(-4,4)
            drawdot(x+ex,y+ey, "black")
        for i in range(3):
            ex = random.randint(-3,3)
            ey = random.randint(-3,3)
            drawdot(x+ex,y+ey, "white")
        canvas1.update()


    def timerupdate():
    ...
        if grid[x1][y1] == 1:
           if player1alive:
                explosion(x1,y1) 
           player1alive = False  
        if grid[x2][y2] == 1:
           if player2alive:
                explosion(x2,y2) 
           player2alive = False