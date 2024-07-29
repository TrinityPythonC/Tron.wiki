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