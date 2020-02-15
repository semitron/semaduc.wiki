# How to run the demo?  
## Through these 10 steps you will learn how to use the SEMADUC Development Kit.   
 
1. Connect ADI COG Click Shield to EV-COG-AD4050 board.    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/ADI_COG_Click%20_Shield_to_EV-COG-AD4050.JPG" alt="ADI COG" width="300"></p>  
   
1. Connect AD-SDIO 2 click to mikroBUS™ 1.    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/AD-SDIO%202Click_to_MicroBus1.JPG" alt="AD-SDIO"  width="300"></p>     
 
1. Connect RS485 Isolator 2 click to mikroBUS™ 2.   
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/RS485%20isolator2%20click_to_MicroBus2.JPG" alt="RS485 isolator2" width="300"></p>  

1. Connect Click boards™ with wires as the picture shows:    

    A connector on AD-SDIO 2 click > Z  connector on RS485 Isolator 2 click    
    GND on AD-SDIO 2 click > GND on RS485 Isolator 2 click    
    A connector on RS485 Isolator 2 click > Z connector on RS485 Isolator 2 click     
    B connector on RS485 Isolator 2 click > Y connector on RS485 Isolator 2 click    

    _Note: The color of supplied wires in the package may vary._  
   
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Click_Board_Connection.JPG" alt="AD20SDIO" width="500"></p>  
 
1. Connect EV–COG–AD4050 board to PC using USB Type B cable.  
   (included in the packaging).
    
    _Note: Turn the switch ON and the MBED 
diode, PWR diode, the LED 1 diode and 
LED 3 diode will illuminate._   
  
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/EV%E2%80%93COG%E2%80%93AD4050-board_to_PC.JPG" width="300"></p>


1. EV-COG-AD4050 board ﬁrmware may be updated by dragging the demo.bin ﬁle to the drive that appears in Windows when USB is connected.        
      
1. Press RST button to restart the board and start the application.      
    
1. Open Semaduc application for PC (Figure 1) and connect to an appropriate serial port (Figure 2).   
    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Semaduc_Application.JPG" alt="SEMADUC Application" width="300"></p>  
  
    **_Figure 1_**  
    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Serial_Port_Connection.JPG" alt="Serial Port connection" width="300"></p>  
  
    **_Figure 2_**  

1. Type text in the TX: ﬁeld and click send or hit enter to send your message.   
      
1. MCU should return the message you have sent in the RX: ﬁeld,
and plot a message sampled from the AD-SDIO 2 click (Figure 3).      
   Now you can send text to verify your demo!   

 <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Serial_Port_Connection.JPG" alt="Serial Port connection" width="300"></p>  
  
    **_Figure 3_** 

  <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Sampled_Plot.JPG" alt="SEMADUC Kit-GUI" width="300" ></p>    

   **_Figure 3_**   
