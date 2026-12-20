
# Hardware Connections

## Controller
ESP8266 NodeMCU

## Sensor Connections

### MPU6050 Sensors
- Interface: I2C
- SDA: I2C SDA connection
- SCL: I2C SCL connection
- VCC and GND: As per module specifications

### DS18B20
- Interface: One-Wire
- Data: Configured digital GPIO
- Pull-up resistor: 4.7K ohm

### GPS Module
- Module: NEO-6M
- Communication: UART

### LoRa Module
- Module: RA-02
- Communication: SPI

### LCD
- Module: 16x2 I2C
- Communication: I2C

### Alert System
- Buzzer: Configured GPIO through suitable driver
- LED: Configured GPIO with current-limiting resistor

## Note
Use the actual tested GPIO pin assignments
from the prototype firmware.

Verify voltage compatibility and avoid
GPIO conflicts before powering the circuit.



## RailSafe Hardware Prototype

![RailSafe Hardware Components](../images/railsafe-hardware.png)

**Project:** AI-Powered Predictive Railway Track Health Monitoring System
