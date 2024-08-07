First create variables for the AI player

```
AIalive = True
xai = 100  # AI x-location
yai = 50   # AI y-location
dxai = 0   # AI x speed
dyai = 1   # AI y speed
```


Now create a function to choose the direction for the AI player when it encounters a wall

```
def goclearAI():
    global dxai, dyai, AIalive
    dxai = 0
    dyai = 0
    godirections = []
    if grid[xai+1][yai] == 0:
        godirections.append("right")
    if grid[xai-1][yai] == 0:
        godirections.append("left")
    if grid[xai][yai+1] == 0:
        godirections.append("down")
    if grid[xai][yai-1] == 0:
        godirections.append("up")
    if godirections == []:
       if AIalive:
            explosion(xai,yai)
       AIalive = False
    else:
      go = random.choice(godirections)
      if go == "right": dxai = 1
      elif go == "left": dxai = -1
      elif go == "up": dyai = -1
      elif go == "down": dyai = 1
```

Here is the function to control the AI. Most of the time it does not change `dxai` and `dyai`, since the robot normally moves in a straight line. 
If it encounters a wall then the robot changes direction about 99% of the time.
If it does not encounter a wall then it makes a random turn about 1% of the time.

```
def controlAI():
    if grid[xai+dxai][yai+dyai] == 1:
        if random.randint(1,100) > 1 : # turn to avoid wall
           goclearAI()
    elif random.randint(1,100) > 98: # make a random turn
        goclearAI()
```

Finally, we update the position of the robot in `timerupdate()`:

```
def timerupdate():
    global x1,x2,y1,y2,xai,yai, player1alive, player2alive, AIalive
    controlAI()
...
    if AIalive:
      xai = xai + dxai
      yai = yai + dyai
    if grid[xai][yai] == 1:
       if AIalive:
            explosion(xai,yai)
       AIalive = False
    if AIalive:  
       drawdot(xai,yai,AIcolour)
```