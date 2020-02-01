# Wie startet man das Demo?  
## Die folgenden 11 Schritte führen Sie in das SEMADUC Entwicklungskit ein.   
 
1. Stecken Sie das ADI COG Click Shield auf das EV-COG-AD4050 Board.  
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture1.png" alt="cute1" title="ADI COG" width="200"></p>  

1. Stecken Sie das AD-SDIO 2 Click auf den mikroBUS 1 Sockel.  
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture2.png" alt="cute1" title="ADI COG" width="200"></p>     
 
1. Stecken Sie das RS485 isolator 2 Click auf den mikroBUS 2 Sockel. 
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>  

1. Verdrahten Sie die Click Boards wie auf den Bildern gezeigt:  

    Anschluss A von AD-SDIO 2 Click > Anschluss Z von RS485 isolator 2 Click  
    GND von AD-SDIO 2 Click > GND von RS485 isolator 2 Click  
    Anschluss A von RS485 isolator 2 Click > Anschluss Z von RS485 isolator 2 Click   
    Anschluss B von RS485 isolator 2 Click > Anschluss Y von RS485 isolator 2 Click  

    Hinweis: Farbe der Drähte kann variieren.
   
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>  
 
1. Verbinden Sie das EV–COG–AD4050 Board und den PC mit dem USB Typ B Kabel.  
    
    Hinweis: stellen Sie den Schalter auf ON und LED 1 und LED 2 leuchten.   
  
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>


1. Eventuell müssen Sie die EV-COG-AD4050 Firmware aktualisieren:  
      
    ziehen Sie die Datei demo.bin auf das Laufwerk, das in Windows beim USB Anschluss erscheint.  
    
1. Drücken Sie die Taste RST, um das Board und die Firmware neu zu starten.  
    
1. Öffnen Sie die SEMADUC App für den PC (Bild 1) und stellen Sie die Verbindung mit dem richtigen seriellen Port her (Bild 2)  
    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>  
    
    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/TBD.png" alt="Block Diagram" title="Block Diagram" width="250"></p>  

1. Tippen Sie den zu sendenden Text in das Feld hinter TX:   

1. Klicken Sie auf Send oder drücken Sie Enter, um Ihre Nachricht zu senden.  

1. Die MCU gibt Ihre gesendete Nachricht im Feld hinter RX: wieder, und zeichnet einen Grafen der vom AD-SDIO 2 Click aufgenommenen Signale (Bild 3)  
    Jetzt können Sie weitere Texte senden, um das Demo zu verifizieren!  

    <p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture3.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>   

**_Bild 1_**     
<p> &nbsp; </p>

<p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture4.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>   

**_Bild 2_**    
<p> &nbsp; </p>

<p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture5.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>   

**_Bild 3_**    
 









