# How to run the demo?
## Through these 11 steps you will learn how to use the Semaduc Development Kit.   
 
1. Connect ADI COG Click Shield to EV-COG-AD4050 board.    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/ADI%20COG%20CLICK%20SHIELD%20BOARD1.JPG" alt="ADI COG" title="ADI COG" width="230"></p>   

    ![ADI COG](https://github.com/semitron/semaduc/blob/master/Images/ADI%20COG%20CLICK%20SHIELD%20BOARD1.JPG)  

1. Connect AD-SDIO 2 click to mikroBUS 1.     
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture2.png" alt="cute1" title="ADI COG" width="200"></p>     
 
1. Connect RS485 isolator 2 click to mikroBUS 2.   
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>  

1. Connect click boards with wires as the picture shows:    

    A connector on AD-SDIO 2 click > Z  connector on RS485 isolator 2 click    
    GND on AD-SDIO 2 click > GND on RS485 isolator 2 click    
    A connector on RS485 isolator 2 click > Z connector on RS485 isolator 2 click     
    B connector on RS485 isolator 2 click > Y connector on RS485 isolator 2 click    

    _Note: The color of the wires may vary._  
   
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>  
 
1. Connect EV–COG–AD4050 board to PC using USB Type B cable.    
    
    _Note: Turn the switch ON and the LED 1 and LED 2 will illuminate._   
  
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>


1. EV-COG-AD4050 board ﬁrmware may be updated by dragging the demo.bin ﬁle to the drive that appears in Windows when USB is connected.    
      
    ziehen Sie die Datei demo.bin auf das Laufwerk, das in Windows beim USB Anschluss erscheint.  
    
1. Press RST button to restart the board and start ﬁrmware.      
    
1. Open Semaduc application for PC (Figure 1) and connect to an appropriate serial port (Figure 2)   
    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture3.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>  
  
    **_Figure 1_**  
    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture4.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>  
  
    **_Figure 2_**  

1. Type text to send in the TX: ﬁeld      

1. Click send or hit enter to send your message.     

1. MCU should return the message you have sent in the RX: ﬁeld, and plot a message sampled from the AD-SDIO 2 click (Figure 3)     
    Now you can send text to verify your demo!   

    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture5.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>  
  
    **_Figure 3_**  
