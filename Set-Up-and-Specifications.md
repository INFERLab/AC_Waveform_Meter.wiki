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
The following image describes the sampling and conversion timing diagram of the AD7808, as well as the C code to achieve this.

![Conversion Timing Diagram](https://github.com/INFERLab/AC_Waveform_Meter/blob/master/images/conversion.png?raw=true)

In this picture t<sub>conv</sub> is the conversion time of the AD7606 for all 8 channels. Each channel is represented as Vx, where 'x' is its correspondent number from 1 to 8.

```c
/**
 * 16 bit ADC = 2 bytes per channel
 * TOTAL_RAW_BYTES = channels used * bytes per  channel = 2 * channels used
 */

// Using 8 channels, 8 * 2 = 16 bytes
TOTAL_RAW_BYTES = 16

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
## Raspberry Pi 3


TODO: remapping of serial pins and UART frequency