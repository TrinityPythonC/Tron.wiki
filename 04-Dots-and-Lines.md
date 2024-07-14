This game is made up of dots and lines.

We use the `create_line()` function to create dots and then lines are made up of dots.

     from tkinter import *

     mainwin = Tk()
     mainwin.geometry("800x600")

     canvas1= Canvas(mainwin,width=800,height=600, bg = "black")
     canvas1.place(x=0,y=0)

     grid = []  # playfield, 500 by 500`    
     for i in range(500):
        L=[]   
        for j in range(500):      
           L.append(0)    
        grid.append(L)    


    def drawdot(x,y,colour):
        global grid
        grid[x][y] = 1
        canvas1.create_line(x*4,y*4,x*4+4,y*4,width=4,fill=colour)


    def drawline(x,y,dx,dy,n,colour):
        for i in range(n):
            drawdot(x+dx*i,y+dy*i,colour)

     mainwin.mainloop()