# How to run the demo?
## Through these 11 steps you will learn how to use the Semaduc Development Kit.   
 
1. Connect ADI COG Click Shield to EV-COG-AD4050 board.    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture1.png" alt="cute1" title="ADI COG" width="200"></p>  

1. Connect AD-SDIO 2 click to mikroBUS 1.     
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture2.png" alt="cute1" title="ADI COG" width="200"></p>     
 
1. Connect RS485 isolator 2 click to mikroBUS 2.   
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>  

1. Connect click boards with wires as the picture shows:    

    A connector on AD-SDIO 2 click > Z  connector on RS485 isolator 2 click    
    GND on AD-SDIO 2 click > GND on RS485 isolator 2 click    
    A connector on RS485 isolator 2 click > Z connector on RS485 isolator 2 click     
    B connector on RS485 isolator 2 click > Y connector on RS485 isolator 2 click    

    Note: The color of the wires may vary.  
   
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>  
 
1. Connect EV–COG–AD4050 board to PC using USB Type B cable.    
    
    Hinweis: stellen Sie den Schalter auf ON und LED 1 und LED 2 leuchten.   
  
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>


1. Eventuell müssen Sie die EV-COG-AD4050 Firmware aktualisieren:  
      
    ziehen Sie die Datei demo.bin auf das Laufwerk, das in Windows beim USB Anschluss erscheint.  
    
1. Drücken Sie die Taste RST, um das Board und die Firmware neu zu starten.  
    
1. Öffnen Sie die SEMADUC App für den PC (Bild 1) und stellen Sie die Verbindung mit dem richtigen seriellen Port her (Bild 2)  
    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture3.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>  
  
    **_Bild 1_**  
    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture4.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>  
  
    **_Bild 2_**  

1. Tippen Sie den zu sendenden Text in das Feld hinter TX:   

1. Klicken Sie auf Send oder drücken Sie Enter, um Ihre Nachricht zu senden.  

1. Die MCU gibt Ihre gesendete Nachricht im Feld hinter RX: wieder, und zeichnet einen Grafen der vom AD-SDIO 2 Click aufgenommenen Signale (Bild 3)  
    Jetzt können Sie weitere Texte senden, um das Demo zu verifizieren!  

    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture5.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>  
  
    **_Bild 3_**  
