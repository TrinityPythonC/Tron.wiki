    # status text box
    canvas2= Canvas(mainwin,width=798,height=78, bg = "grey")
    canvas2.place(x=0,y=600)

    # Print text (labels) on screen
    canvastext= Canvas(mainwin,width=784,height=64, bg = "black")
    canvastext.place(x=6,y=607)
    font1 = ("Arial",16,"bold")
    fontBIG = ("Arial",64,"bold") 
    def printscr(mytext,x,y,mycolour):
        canvastext.create_text(x,y,text=mytext, fill=mycolour,font=font1, anchor="sw") 

    def printBIG(mytext,x,y,mycolour):
        canvas1.create_text(x,y,text=mytext, fill=mycolour,font=fontBIG, anchor="sw") 

    def printscores():
        printscr("Player 1 keyboard controls: w, a, s, d",10,24,player1colour)
        printscr("Score: "+str(score1),160,49,player1colour)
        printscr("Player 2 keyboard controls: i, j, k, l",420,24,player2colour)
        printscr("Score: "+str(score2),560,49,player2colour)

    printscores()