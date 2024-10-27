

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
| 24  | GPIO18      | SG90     | B             |
| 25  | GPIO19      | SG90     | D             |
| 26  | GPIO20      | SG90     | C             |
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

## SG90

```python
import machine
import time
from machine import PWM

pwms = {
    "sg90a": PWM(machine.Pin(21, machine.Pin.OUT)),
    "sg90b": PWM(machine.Pin(20, machine.Pin.OUT)),
    "sg90c": PWM(machine.Pin(19, machine.Pin.OUT)),
    "sg90d": PWM(machine.Pin(18, machine.Pin.OUT)),
}

# サーボが動作可能な範囲です
ANGLE_RANGE = 180
# サーボに指定するPWMの時間の範囲です
TIME_RANGE  = 1.9
# サーボに指定できる最小の時間です
MIN_TIME    = 0.5
# サーボのPWMの周期時間です
CYCLE_TIME  = 20.0

# 
#  角度⇒PWM信号に変換する関数です
#
def moveServo(pwm, angle ):

    # 入力角度のチェックです。±90以外はエラーにします
    if  angle < -90  or angle > 90 :
        return False

    # 指定角度を、0～180の表現に変えます
    angle = angle + 90

    # 指定角度を、全体(180度)中の割合に変換します
    percent =  angle  / ANGLE_RANGE

    # 割合を時間の範囲に適応して、指定角度を動かす時間を計算します
    addTime = TIME_RANGE * percent

    # 時間範囲は0.5から始まるので0.5に指定角度の時間を足します
    time = MIN_TIME + addTime

    # 指定角度の時間を、20msecの周期中の割合(%)に変換します
    ratio = time / CYCLE_TIME
    
    # 16bit(0~65535)の値(整数)に変換します。
    ratio = (int)(65535 *  ratio)
    
    # 動作実行します
    pwm.duty_u16(ratio)

    return True

#
#  メイン処理
#
for pwm in pwms.values():
    pwm.freq(50)


for key, pwm in pwms.items():

    # 60度
    moveServo(pwm, 60)
    print(f"{key} : 60")
    time.sleep(1)

    # 0度
    moveServo(pwm, 0)
    print(f"{key} : 0")
    time.sleep(1)

    # -60度
    moveServo(pwm, -60)
    print(f"{key} : -60")
    time.sleep(1)

    # 0度
    moveServo(pwm, 0)
    print(f"{key} : 0")
    time.sleep(1)
```

## スイッチ

```python
from machine import Pin
import time

sws = {
    "swa": Pin(12, Pin.IN, Pin.PULL_UP),
    "swb": Pin(13, Pin.IN, Pin.PULL_UP),
    "swc": Pin(14, Pin.IN, Pin.PULL_UP),
    "swd": Pin(15, Pin.IN, Pin.PULL_UP),
}

while True:
    for key, sw in sws.items():
        print(key, sw.value())
    print("=" * 10)
    time.sleep(0.5)
```


