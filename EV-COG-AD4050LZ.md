# EV-COG-AD4050LZ: COG Development Board with the Ultra-low power ADuCM4050 MCU    
The _EV-COG-AD4050LZ_ is a modular Internet of Things (IoT) development platform based on the _ADuCM4050_ ultra low power microcontroller (MCU) with integrated power management for processing, control, and connectivity. The MCU system is based on the ARM® Cortex®-M4F processor, a collection of digital peripherals, embedded SRAM and flash memory, and an analog subsystem which provides clocking, reset, and power management capability in addition to an analog-to-digital converter (ADC) subsystem. The _ADuCM4050_ has industry leading ultra low power which makes it ideal for developing battery powered and self powered wireless sensor nodes. The COG platform uses CrossCore Embedded Studio, an open source Eclipse based Integrated Development Environment (IDE), which can be downloaded free of charge. The platform contains many hardware and software example projects to make it easier for customers to prototype and create connected systems and solutions for Internet of Things (IoT) applications.  

### Product Image  

<p align="center"><img src="https://github.com/semitron/semaduc/blob/master/Images/EV-COG-AD4050LZ%20Base%20Board.png" alt="EV-COG-AD4050LZ" width="400"></p>   

### Block Diagram   
<p><img src="https://github.com/semitron/semaduc/blob/master/Images/EV-COG-AD4050LZ_Blockdiagram.png" alt="EV-COG-AD4050LZ" width="700"></p>  

### The COG IoT development kit is modular in nature and comprises of:  
* An MCU COG (such as the EV-COG-AD4050LZ) which has an on-board debugger and test-points for monitoring energy consumption.  
* An optional connectivity COG (such as the EV-COG-BLEINTP1Z) which offers BTLE, LPWAN or WiFi connectivity options.  
* An optional application specific add-on board (Gear) which might have an optimized sensor signal chain, specific to the use-case. For example - an add-on board targeted at smart agriculture use-cases might have Light, Temperature and Humidity Sensors. For initial prototyping, a specialized Gear is available which provides access to Arduino and PMOD connectors in addition to debug connectors.     


## ADuCM4050: Ultra-Low Power ARM Cortex-M4F MCU with Integrated Power Management

The _ADuCM4050_ microcontroller unit (MCU) is an ultra low power integrated microcontroller system with integrated power management for processing, control, and connectivity. The MCU system is based on the ARM® Cortex®-M4F processor. The MCU also has a collection of digital peripherals, embedded static random access memory (SRAM) and embedded flash memory, and an analog subsystem that provides clocking, reset, and power management capabilities in addition to an analog-to-digital converter (ADC) subsystem.  

<p align="center"><img src="https://github.com/semitron/semaduc/blob/master/Images/ADuCM4050-CB-72-3.png" alt="ADuCM4050-CB" width="330"></p>    

### Features  

* ARM Cortex-M4F processor at 52 MHz with FPU, MPU, ITM with SWD interface  
* EEMBC ULPMark™-CP score (3 V): 189  
* Peripherals:  
  * Digital: 3 SPI interfaces to enable glueless interface to sensors, radios, and converters, 1 I2C and 2 UART peripheral interfaces   
  * Analog: 12-bit SAR ADC, 1.8 MSPS, 8 channels, and digital comparator    
* Memory options   
  * 512 kB of embedded flash memory with ECC  
  * 4 kB of cache memory to reduce active power  
  * 128 kB of configurable system SRAM with parity  
* Single-supply operation (connected to VBAT pins): 1.74 V to 3.6 V    

### Block Diagram  

<p align="center"><img src="https://github.com/semitron/semaduc/blob/master/Images/ADuCM4050-fbl.png" alt="ADuCM4050-CB Block Diagram" width="700"></p>   

## Reference documentation  
* [BOM](../blob/master/Bill%20of%20Materials/05-047034-01-d_replacements_January2020.csv)
* [Schematics](../blob/master/Schematics/aducm4050_cog_schematic.pdf)
* [CAD](../blob/master/CAD/ev-cog-ad4050lzboarddesigndatabase.zip)

