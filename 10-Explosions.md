After a player collides with a wall, we can create an explosion as follows:

```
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

def drawdot(x,y,colour):
    global grid
    grid[x][y] = 1
    if colour == "black":
        grid[x][y] = 0
    canvas1.create_line(x*4,y*4,x*4+4,y*4, width =4, fill=colour)
    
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
```
