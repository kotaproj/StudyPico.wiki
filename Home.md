

| no  |    name     |   role   |  description  |
| --- | ----------- | -------- | ------------- |
| 1   | GPIO0       | I2C0     | SDA           |
| 2   | GPIO1       | I2C0     | SCL           |
| 3   | GND         | GND      | -             |
| 4   | GPIO2       | SPI0     | SCK           |
| 5   | GPIO3       | SPI0     | TX            |
| 6   | GPIO4       | SPI0     | RX            |
| 7   | GPIO5       | SPI0     | CS            |
| 8   | GND         | GND      | -             |
| 9   | GPIO6       | Reserve  | -             |
| 10  | GPIO7       | Reserve  | -             |
| 11  | GPIO8       | UART1    | TX            |
| 12  | GPIO9       | UART1    | RX            |
| 13  | GND         | GND      | -             |
| 14  | GPIO10      | LED      | A             |
| 15  | GPIO11      | LED      | B             |
| 16  | GPIO12      | SWITCH   | A             |
| 17  | GPIO13      | SWITCH   | B             |
| 18  | GND         | GND      | -             |
| 19  | GPIO14      | SWITCH   | C             |
| 20  | GPIO15      | SWITCH   | D             |
| 21  | GPIO16      | Reserve  | -             |
| 22  | GPIO17      | Reserve  | -             |
| 23  | GND         | GND      | -             |
| 24  | GPIO18      | SG90     | D             |
| 25  | GPIO19      | SG90     | C             |
| 26  | GPIO20      | SG90     | B             |
| 27  | GPIO21      | SG90     | A             |
| 28  | GND         | GND      | -             |
| 29  | GPIO22      | Reserve  | -             |
| 30  | RUN         | RUN      |               |
| 31  | GPIO26_ADC0 | ADC0     |               |
| 32  | GPIO27_ADC1 | ADC1     |               |
| 33  | AGND        | AGND     | ADCのGND基準  |
| 34  | GPIO28_ADC2 | Reserve  | -             |
| 35  | ADC_VREF    | ADC_VREF | ADCの電圧基準 |
| 36  | 3V3         | 3.3V     | -             |
| 37  | 3V3_EN      | 3V3_EN   | -             |
| 38  | GND         | GND      | -             |
| 39  | VSYS        | VSYS     | 5V            |
| 40  | VBUS        | VBUS     | -             |



## LED

```python
from time import sleep
import machine

LEDS = {
    "ledA": machine.Pin(10, machine.Pin.OUT),
    "ledB": machine.Pin(11, machine.Pin.OUT),
}

for led in LEDS.values():
    led.on()
    sleep(1)
    led.off()
    sleep(1)

    led.on()
    sleep(1)
    led.off()
    sleep(1)

    led.on()
    sleep(1)
    led.off()
    sleep(1)
```