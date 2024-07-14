Now create a grid to store the location of the dots that make up the lines. We use this to detect collisions between the lines

     from tkinter import *

     mainwin = Tk()
     mainwin.geometry("800x600")

     canvas1= Canvas(mainwin,width=800,height=600, bg = "black")
     canvas1.place(x=0,y=0)

     grid = []  # playfield, 500 by 500    
     for i in range(500):
        L=[]   
        for j in range(500):      
           L.append(0)    
        grid.append(L)    

     mainwin.mainloop()

