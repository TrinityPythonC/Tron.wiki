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

     mainwin.mainloop()