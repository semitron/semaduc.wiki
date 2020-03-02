# SEMADUC GUI
The SEMADUC GUI is a Windows application which can be downloaded [here](https://github.com/semitron/semaduc/blob/master/SEMADUC_v100.zip). It runs on your PC and connects to the EV-COG-AD4050 board via a USB connection. The GUI uses a command and response protocol to exchange data with the SEMADUC Kit.

Once the GUI is running, you must first select the correct COM port from the "Port" drop down. Then click on "Connect." When successful, "Connected" is displayed as shown below.

<img src="https://github.com/semitron/semaduc/blob/master/Images/GUI_port.png" alt="ADI COG" title="ADI COG" width="550">

You can type a short message into the "TX" edit box. This message is sent to the EV-COG_AD4050 board via the USB connection. The ADuCM4050 microcontroller then sends this data across the MikroBUS™ via the ADI COG CLICK SHIELD to the RS485 Isolator 2 Click board. This ASCII message is transmitted on the RS485 line which is connected to an analog input of the AD-SDIO 2 Click board. This data is then sampled, digitized, and transmitted across the MikroBUS™ via the ADI COG CLICK SHIELD back to the ADuCM4050 microcontroller on the EV-COG-AD4050 board. The digital samples are then transmitted from EV-COG_AD4050 board to the GUI application via the USB connection, and then displayed in the GUI window as shown below. This image shows the high and low values of the signal, verifying the RS485 and ADC functionality of the two Click boards™.

The RS485 TX port is also connected to its RX port. This data is received by the processor and transmitted to the PC via the USB connection. This message reception is verified by looking at the message in the "RX" edit box in the GUI.

<img src="https://github.com/semitron/semaduc/blob/master/Images/GUI_message.png" alt="ADI COG" title="ADI COG" width="560">

By looking at an ASCII table, you can verify the correct bit states of the message, and experiment with different messages to confirm functionality. The GUI is a starting point which illustrates the ability to communicate with the SEMADUC kit. You can create your own PC application and also modify the EV-COG_AD4050 to further extend the functionality, support other on board peripherals, or communicate with additional Click boards™. 

## Communications Protocol  

### SEMADUC serial protocol documentation  

SEMADUC serial protocol is a serial communication protocol operating at Baud Rate 115200, where the master (GUI) sends a message and the slave (EV-COG AD4050LZ firmware) responds with a message that contains the loop backed message from (RS485 isolator 2 click), and the same message sampled from(AD-SDIO 2 click).   

<START_BYTE><PROTOCOL_VERSION><...DATA...><END_BYTE>  

| FORMAT | DESCRIPTION | SIZE |
|--------|-------------|------|
| START_BYTE | '0x02' | 1 byte |
| PROTOCOL_VERSION | '0x01' | 1 byte |
| DATA | Data payload | 1byte - 100 bytes |
| CRC | CRC8 of payload | 1 byte |
| END_BYTE | '0x03' | 1 byte |