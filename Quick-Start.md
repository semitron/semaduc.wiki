# How to run the demo?  
## Through these 8 steps you will learn how to use the SEMADUC Development Kit.   
 
1. Connect ADI COG Click Shield to EV-COG-AD4050 board.    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/ADI_COG_Click%20_Shield_to_EV-COG-AD4050.JPG" alt="ADI COG" width="300"></p>  
   
1. Connect AD-SDIO 2 click to mikroBUS™ 1.    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/AD-SDIO%202Click_to_MicroBus1.JPG" alt="AD-SDIO"  width="300"></p>     
 
1. Connect RS485 Isolator 2 click to mikroBUS™ 2.   
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/RS485%20isolator2%20click_to_MicroBus2.JPG" alt="RS485 isolator2" width="300"></p>  

1. Connect Click boards™ with wires as the picture shows:    

    A connector on AD-SDIO 2 Click > A connector on RS485 Isolator 2 Click     
    GND on AD-SDIO 2 Click > GND on RS485 Isolator 2 Click    
    Y connector on RS485 Isolator 2 Click > A connector on RS485 Isolator 2 Click    
    Z connector on RS485 Isolator 2 Click > B connector on RS485 Isolator 2 Click     

    > **Note:** The color of supplied wires in the package may vary.  
   
  
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Click_Board_ConnectionNew.JPG" alt="Click_Board_Connection" width="500"></p>  


 
1. Connect EV–COG–AD4050 board to PC using USB Type B cable (included in the packaging).
    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/EV%E2%80%93COG%E2%80%93AD4050-board_to_PC.JPG" width="300"></p>


1. Turn the switch _ON_ and the _MBED_ diode, _PWR_ diode, the _LED 1_ diode and _LED 3_ diode will illuminate.          
      
1. Open Semaduc application for PC (Figure 1) and connect to an appropriate serial port (Figure 2). Type text in the TX: field and click send or hit enter to send your message.     
    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Semaduc_Application.JPG" alt="SEMADUC Application" width="300"><br><b><i>&nbsp;&nbsp; Figure 1</i></b></p>  
  
     
    
    <p>&nbsp;<img src="https://github.com/semitron/semaduc/blob/master/Images/Serial_Port_Connection.JPG" alt="Serial Port connection" width="300"><br><b><i>&nbsp; Figure 2</i></b></p>  
  
    

1. MCU should return the message you
have sent in the RX: field, and plot a
message sampled from the AD-SDIO
2 click (Figure 3).     

    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Sampled_Plot.JPG" alt="SEMADUC Kit-GUI" width="300" ><br><b><i> Figure 3</i></b></p>    

    
  > **NOTE:** When necessary, EV-COG AD4050 board firmware may be updated. This is done by simply dragging the new firmware (.bin) file to the drive
that appears in Windows when USB cable is connected to the board and the board is powered up as previously described. The latest firmware and
application versions are available for download at the product wiki page. 
