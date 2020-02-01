# Wie startet man das Demo?  
## Die folgenden 11 Schritte führen Sie in das SEMADUC Entwicklungskit ein.   
 
<p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture1.png" alt="cute1" title="ADI COG" width="250" height="auto"></p> 
1.Stecken Sie das ADI COG Click Shield auf das EV-COG-AD4050 Board.  
<p> &nbsp; </p>

<p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture2.png" alt="cute1" title="ADI COG" width="250" height="auto"></p> 
1.Stecken Sie das AD-SDIO 2 Click auf den mikroBUS 1 Sockel.    
<p> &nbsp; </p>

<p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture1.png" alt="cute1" title="ADI COG" width="250" height="auto"></p> 
3.Stecken Sie das RS485 isolator 2 Click auf den mikroBUS 2 Sockel.  
<p> &nbsp; </p>

<p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture2.png" alt="cute1" title="ADI COG" width="250" height="auto"></p> 
4.Verdrahten Sie die Click Boards wie auf den Bildern gezeigt:
Anschluss A von AD-SDIO 2 Click > Anschluss Z von RS485 isolator 2 Click  
GND von AD-SDIO 2 Click > GND von RS485 isolator 2 Click  
Anschluss A von RS485 isolator 2 Click > Anschluss Z von RS485 isolator 2 Click   
Anschluss B von RS485 isolator 2 Click > Anschluss Y von RS485 isolator 2 Click   
<p> &nbsp; </p>

<p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture1.png" alt="cute1" title="ADI COG" width="250" height="auto"></p> 
5.Verbinden Sie das EV–COG–AD4050 Board und den PC mit dem USB Typ B Kabel.   
<p> &nbsp; </p>
Hinweis: stellen Sie den Schalter auf ON und LED 1 und LED 2 leuchten.   
<p> &nbsp; </p>


6.Eventuell müssen Sie die EV-COG-AD4050 Firmware aktualisieren:  
ziehen Sie die Datei demo.bin auf das Laufwerk, das in Windows beim USB Anschluss erscheint.  

7.Drücken Sie die Taste RST, um das Board und  
die Firmware neu zu starten.   

8.Öffnen Sie die SEMADUC App für den PC
(Bild 1) und stellen Sie die Verbindung
mit dem richtigen seriellen Port her (Bild 2)   

9.Tippen Sie den zu sendenden Text in das Feld hinter TX:   

10.Klicken Sie auf Send oder drücken Sie Enter, um Ihre Nachricht zu senden.  

11.Die MCU gibt Ihre gesendete Nachricht im Feld hinter RX: wieder, und zeichnet einen Grafen der vom AD-SDIO 2 Click aufgenommenen Signale (Bild 3)  
Jetzt können Sie weitere Texte senden, um das Demo zu verifizieren!    

<p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture3.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>   

**_Bild 1_**     
<p> &nbsp; </p>

<p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture4.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>   

**_Bild 2_**    
<p> &nbsp; </p>

<p><img src="https://github.com/semitron/semaduc/blob/master/Images/Picture5.png" alt="cute1" title="ADI COG" width="250" height="auto"></p>   

**_Bild 3_**    
 









