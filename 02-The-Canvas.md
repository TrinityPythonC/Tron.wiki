Now add a canvas to draw on

    from tkinter import *

    mainwin = Tk()
    mainwin.geometry("800x600")

    canvas1= Canvas(mainwin,width=800,height=600, bg = "black")
    canvas1.place(x=0,y=0)

    mainwin.mainloop()
