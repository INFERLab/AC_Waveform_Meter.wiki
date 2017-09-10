## Pin Mapping 

### ADC - Micro controller
The following table shows the current pin connections between the ADC and the micro controller.

| AD7606               |Atmega328p |Description |
|:--------------------:|:---------:|:----------:|
|RANGE                 |    5V     |Input voltage range ±10V. For voltage range ±5V, set to 0V |
|CONVST A, CONVST B    |    PD05   |Start conversion when both changes to logic high|
|RESET                 |    PD04   |Reset input
|~RD/SCLK              |    PB05   |Serial clock input for data transfers
|~CS                   |    PB02   |Chip select, frames the serial read transfer and clock out MSB of serial output data
|BUSY                  |    PD03   |Remains high until all conversions for all channels are completed
|DB07/D<sub>OUT</sub>A |    PB04   |Outputs serial conversion data (MSB)


### Micro controller - Raspberry Pi 3
|Atmega329p | Raspberry Pi 3| Description |
|:---------:|:-------------:|:-----------:|
| PB03      | GPIO 29       | Master Output Slave Input (MOSI) |
| PB04      | GPIO 31       | Master Input Slave Output (MISO) |
| PB05      | GPIO 33       | Serial Clock (SCK) |
| PC06      | GPIO 35       | Reset |

## Reading from the ADC
The following image describes the sampling and conversion timing diagram of the AD7606, as well as the C code to achieve this.

![Conversion Timing Diagram](https://github.com/INFERLab/AC_Waveform_Meter/blob/master/images/conversion.png?raw=true)

In this picture t<sub>conv</sub> is the conversion time of the AD7606 for all 8 channels. Each channel is represented as Vx, where 'x' is its correspondent number from 1 to 8. The communication between the micro controller and the ADC is carried out by the SPI protocol.

```c
#include <SPI.h>

/**
 * 16 bit ADC = 2 bytes per channel
 * TOTAL_RAW_BYTES = channels used * bytes per  channel = 2 * channels used
 */

// Using 8 channels, 8 * 2 = 16 bytes
TOTAL_RAW_BYTES = 16

byte rawCode[TOTAL_RAW_BYTES];

// Set PD05/CONVST to LOW
PORTD &= 0b11011111;
delayMicroseconds(10);

// Set PD05/CONVST to HIGH
PORTD |= 0b00100000;
 
// wait for conversion to complete, if BUSY is HIGH while conversion
while ((PIND & 0b00001000) == 8);

// Set PB02/CS to LOW
PORTB &= 0b11111011;

/**
 * Read two bytes (16 bits) for each channel from the ADC, 
 * starting with the MSB and channel 1 (V1).
 * Final value of the array will be:
 * rawCode[0]   MSByte V1
 * rawCode[1]   LSByte V1
 *           ...
 * rawCode[14]  MSByte V8
 * rawCode[15]  LSByte V8
 */ 
for (int i = 0; i < TOTAL_RAW_BYTES; i++) {
    rawCode[i] = SPI.transfer(0x00);
}
```
The values are read from the ADC, their coding is two's complement, and need to be multiplied by the
ADC transfer function to obtain their float values. The function can be found at the AD7606 datasheet
and it is also described below:

_scale factor = Full Swing Range/ 2<sup>16</sup>_

If RANGE pin is connected to logic high:

_scale factor = FSR / 2<sup>16</sup> = 20 / 65,536 = 0.00030517578125_

## Raspberry Pi 3

The following set up has been tested using Raspbian OS. Once the OS has been installed, the serial port and speed need to be adjusted; unlike the Raspberry Pi 2 (RPi2) the RPi3 has bluetooth capability that is mapped to the traditional GPIO pins. We can check this by running:

```sh
$ ls -l /dev/
```
![Default GPIO Mapping](https://github.com/INFERLab/AC_Waveform_Meter/blob/master/images/defaultMap.png?raw=true)

We can see the pin mapping above and notice that the serial port alias serial0 (default serial port) is pointing to the "mini-UART" (a less complete hardware UART). We want to use the complete UART, which can be found in /dev/ttyAMA0 and it is being used by serial1, bluetooth in the RPi3. We can disable bluetooth completely or swap the ports; we proceed to do the latter. In terms of speed, the maximum bad rate of the RPi3 is determined by the following equation: 

_maxBaudRate = UART<sub>clock</sub> / 16_

The desired maximum Baud rate would be the maximum allowed by the Atmega328p, with a 16MHz external oscillator, that is 2Mbps. In order to achieve this, we need to set the RPi3 UART clock to 32000000. We proceed to modify the configuration file in the boot folder:

```sh
$ sudo nano /boot/config.txt 
```

At the end of this file, the following should be added.

```
enable_uart = 1
init_uart_clock = 32000000
dtoverlay = pi3−miniuart−bt
```
These lines will enable the UART hardware, set the right UART clock speed so that it can handle 2Mbps, and lastly used the UART for serial and mini-UART for bluetooth. After we save and reboot the system, we run again the following command:

```sh
$ ls −l/dev/ 
```

![Modified GPIO Mapping](https://github.com/INFERLab/AC_Waveform_Meter/blob/master/images/newMap.png?raw=true)

We can see that the alias serial0 now points to the UART /dev/ttyAMA0. 