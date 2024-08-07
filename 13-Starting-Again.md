After two players have crashed, we start again by resetting all the variables:

```
def startagain():
    global x1,y1,dx1,dy1,x2,y2,dx2,dy2,xai,yai,dxai,dyai
    global player1alive, player2alive, AIalive
    global score1, score2
    if AIalive:
            printBIG("AI wins!!!",200,200,"yellow")
    if player1alive:
        score1 = score1 + 1
        printBIG("Player 1 wins!!!",100,200,"yellow")
    if player2alive:
        score2 = score2 + 1
        printBIG("Player 2 wins!!!",100,200,"yellow")
    canvastext.delete("all")
    printscores()
    canvastext.update()
    canvas1.update()
    time.sleep(2)
    player1alive = True
    x1 = 50 
    y1 = 50 
    dx1 = 0 
    dy1 = 1
    player2alive = True
    x2 = 150 # player 2 x-location
    y2 = 50  # player 2 y-location
    dx2 = 0  # player 2 x-speed
    dy2 = 1  # player 2 y-speed
    AIalive = True
    xai = 100  # AI x-location
    yai = 50   # AI y-location
    dxai = 0   # AI x speed
    dyai = 1   # AI y speed
    canvas1.delete("all")
    cleargrid()
    drawwalls()
```
```
def cleargrid():
    global grid
    for i in range(500):
      for j in range(500):
          grid[i][j] = 0
```


Finally, add the following code to the end of `timerupdate`:

```
def timerupdate():
...
    alivecount = sum([player1alive, player2alive, AIalive])
    if alivecount <= 1:
        startagain()
    mainwin.after(100,timerupdate)

```