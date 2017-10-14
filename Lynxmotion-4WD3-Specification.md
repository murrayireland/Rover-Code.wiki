# Lynxmotion 4WD3 Specification

![](https://github.com/murrayireland/Rover-Code/blob/master/images/Lynxmotion_4WD3.png)

## Components
| Component | Description |
| - | - |
| Controller | [Raspberry Pi 3](https://github.com/murrayireland/Rover-Code/wiki/Rover-Components#raspberry-pi-3) |
| Motor controller | [Adafruit 1.2 A DC Motor Driver](https://github.com/murrayireland/Rover-Code/wiki/Rover-Components#adafruit-12-a-dc-motor-driver) |
| Motors | 4 x 7.4 V DC motor, 50:1 gear ratio |
| Power | [7.4 V 3200 mAh LiPo battery](https://github.com/murrayireland/Rover-Code/wiki/Rover-Components#74-v-2s-3600-mah-lipo), via [3 A UBEC](https://github.com/murrayireland/Rover-Code/wiki/Rover-Components#turnigy-3-a-ubec) |
| Sensors | [Sense HAT](https://github.com/murrayireland/Rover-Code/wiki/Rover-Components#sense-hat) |

## Controller

### Raspberry Pi Pin Allocation
#### Key

#### Allocation
| Pin | Use | Type | Use | Pin |
| - | - | - | - | - |
| 1 | 3.3 V to Vcc |  | 5 V blocked | 2 |
| 3 | SDA |  | 5 V to UBEC + | 4 |
| 5 | SCL |  | GND to UBEC - | 6 |
| 7 | |  | | 8 |
