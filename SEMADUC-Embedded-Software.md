# SEMADUC Embedded Software

## Tools Installation and Source Code Acess
The SEMADUC Embedded Software can be downloaded [here](https://github.com/semitron/semaduc/blob/master/SEMADUC_Embedded.zip). It is compiled and built using the Analog Devices CrossCore Embedded Studio IDE. This IDE can be downloaded [here](https://wiki.analog.com/resources/eval/user-guides/ev-cog-ad4050lz/tools/cces_download).

The code can be edited and compiled using the IDE as shown below.
<img src="https://github.com/semitron/semaduc/blob/master/Images/CCES_IDE.jpg" alt="ADI COG" title="ADI COG" width="650">



## Source Code Explanation
![MikroE](http://www.mikroe.com/img/designs/beta/logo_small.png)

---
# AD-SDIO click

---


#### Click library 

- **Author**        : Nemanja Medakovic
- **Date**          : Nov 2019.
- **Type**          : SPI type


# Software Support

We provide a library for the AD-SDIO Click 
as well as a demo application (example), developed using MikroElektronika 
[compilers](http://shop.mikroe.com/compilers). 
The demo can run on all the main MikroElektronika [development boards](http://shop.mikroe.com/development-boards).

Package can be downloaded/installed directly form compilers IDE(recommended way), or downloaded from our LibStock, or found on mikroE github account. 

## Library Description

> This library contains API for the AD-SDIO Click driver.

#### Standard key functions :

- Configuration Object Setup function.
> void adsdio_cfg_setup( adsdio_cfg_t *cfg ); 
 
- Click Initialization function.
> adsdio_err_t adsdio_init( adsdio_t *ctx, adsdio_cfg_t *cfg );

- Click Default Configuration function.
> void adsdio_default_cfg( adsdio_t *ctx );

#### Example key functions :

- Error Handler Setup function.
> void adsdio_set_handler( adsdio_cfg_t *cfg, adsdio_handler_t handler );
 
- Channel Enable function.
> adsdio_err_t adsdio_enable_ch( adsdio_t *ctx, uint8_t channel );

- Channel Function Setup function.
> void adsdio_set_ch_func( adsdio_t *ctx, adsdio_setup_conv_en_ch_t channel, adsdio_setup_ch_func_t ch_func );

- Channel Results Get function.
> adsdio_err_t adsdio_get_conv_results( adsdio_t *ctx, adsdio_setup_conv_en_ch_t channel, uint16_t *data_out );

## Examples Description

> 
> This demo application demonstrates the use of the AD-SDIO click board.
> 

**The demo application is composed of three sections :**

### Application Default Handler

>
> Used to send error report messages from click driver to initialized console module.
> 

```c

void application_default_handler( const unsigned char *err_msg )
{
    log_printf( &console, "\r\n" );
    log_error( &console, err_msg );
    log_printf( &console, "\r\n" );
}
  
```

### Application Init 

>
> Initializes all necessary peripherals and pins used for this click and
> executes a default configuration which includes that channel A will be
> enabled to measure voltage input in the range from 0V to 10V, with 4k8 SPS
> sample rating.
> Also initializes uart console module and sets a default handler for error
> messages logging.
> In this function also Silicon Revision ID will be checked.
> 

```c

void application_init( void )
{
    log_cfg_t console_cfg;
    adsdio_cfg_t adsdio_cfg;
    uint16_t id = DUMMY;

    //  Console module initialization.
    LOG_MAP_USB_UART( console_cfg );
    console_cfg.baud = 115200;
    log_init( &console, &console_cfg );
    log_write( &console, "****        Initializing...        ****",
               LOG_FORMAT_LINE );

    //  Click initialization and error handler setup.
    adsdio_cfg_setup( &adsdio_cfg );
    ADSDIO_MAP_MIKROBUS( adsdio_cfg, MIKROBUS_1 );
    adsdio_set_handler( &adsdio_cfg, application_default_handler );
    adsdio_init( &adsdio, &adsdio_cfg );
    adsdio_reset( &adsdio );

    //  Click default configuration.
    adsdio_default_cfg( &adsdio );

    adsdio_ch_a = DUMMY;

    //  Click ID checking.
    while ( id != ADSDIO_ID_SILICON_REV )
    {
        adsdio_generic_read( &adsdio, ADSDIO_REG_SILICON_REV, &id, NULL );
    }

    log_write( &console, "** AD-SDIO click initialization done **",
               LOG_FORMAT_LINE );
    log_write( &console, "***************************************\r\n",
               LOG_FORMAT_LINE );
}
  
```

### Application Task

>
> Waits until data from the enabled channel is ready and then reads results
> of conversion for channel A and if response is ok, prints the results on the uart console.
> 

```c

void application_task( void )
{
    while ( adsdio_status_pin_ready( &adsdio ) );

    if ( ADSDIO_ERR_STATUS_OK == adsdio_get_conv_results( &adsdio,
                                                       ADSDIO_SETUP_CONV_EN_CHA,
                                                       &adsdio_ch_a ) )
    {
        log_printf( &console, "* CH A converted result is %.3fV\r\n",
                    ( (float)adsdio_ch_a / ADSDIO_RANGE_RESOLUTION ) *
                    ADSDIO_RANGE_VOLT );
        Delay_ms( 100 );
    }
}  

```

## Note

> 
> This click driver supports the following click boards:
>  - AD-SDIO Click board,
>  - AD-SDIO 2 Click board.
> 

The full application code, and ready to use projects can be  installed directly form compilers IDE(recommneded) or found on LibStock page or mikroE GitHub accaunt.

**Other mikroE Libraries used in the example:** 

- MikroSDK.Board
- MikroSDK.Log
- Click.AdSdio

**Additional notes and informations**

Depending on the development board you are using, you may need 
[USB UART click](http://shop.mikroe.com/usb-uart-click), 
[USB UART 2 Click](http://shop.mikroe.com/usb-uart-2-click) or 
[RS232 Click](http://shop.mikroe.com/rs232-click) to connect to your PC, for 
development systems with no UART to USB interface available on the board. The 
terminal available in all Mikroelektronika 
[compilers](http://shop.mikroe.com/compilers), or any other terminal application 
of your choice, can be used to read the message.



---
