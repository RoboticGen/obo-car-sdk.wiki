
# RC OBO Bluetooth RC Car Project

This project turns your OBOCar into a Bluetooth-controlled RC car using the Nordic UART Service (NUS) over BLE. Copy the code below into `boot.py` next to your existing `obocar.py`.

---

## Project Overview

Leverage your OBOCar’s motor methods together with a BLE UART service to receive simple commands (F, B, L, R, STOP) from any phone or tablet running a BLE-UART app (e.g. nRF Connect, Dabble).  

---

## Features

1. **Movement Controls**  
   - **Up / Down / Left / Right**: Move the OBOCar in the corresponding direction.  
   - **Square Icon**: Triggers the **horn**.  
   - Additional icons (triangle, circle, cross, etc.) can also be mapped for custom actions if desired.

2. **App Integration**  
   - We use the **[Dabble App](https://play.google.com/store/apps/details?id=io.dabbleapp)** for the Bluetooth-based controller.  
   - Once installed, you can use the Dabble “Gamepad” module or interface to connect to the OBOCar’s BLE service and send button commands directly.


3. **Easy Setup**  

* Use the following code as `boot.py` with your `obocar.py`.  
* **Upload the Code** to your ESP32 device (using [Thonny](https://thonny.org/) or another MicroPython-friendly tool).
* **Open the Dabble App** on your phone or tablet:
   - Install from [this link](https://play.google.com/store/apps/details?id=io.dabbleapp) if not already installed.
   - Enable Bluetooth and **connect** to the OBOCar’s BLE service.
   - Select the **Gamepad** interface (or the relevant module).
* **Press the Buttons**:
   - The **D-Pad** (arrows) controls forward/backward/left/right movement.
   - The **Square** icon triggers the **horn**.
   - Other icons on the right side (Triangle, Circle, X) can also be customized if needed.

![WhatsApp Image 2025-01-13 at 16 30 53_47854e11](https://github.com/user-attachments/assets/3b21763c-9e5a-4d66-b248-1d211155ac3d)   

---


## `boot.py`

```python
############################################
# RC_OBO Code (boot.py)
############################################

import bluetooth
import struct
import time
from micropython import const
from obocar import OBOCar
from machine import Pin, PWM

# Instantiate your car
oboCar = OBOCar()

# BLE advertisement constants
_ADV_TYPE_FLAGS = const(0x01)
_ADV_TYPE_NAME = const(0x09)
_ADV_TYPE_UUID128_COMPLETE = const(0x07)
_ADV_MAX_PAYLOAD = const(31)

def advertising_payload(name=None, services=None):
    """Build a BLE advertisement payload."""
    payload = bytearray()
    def _append(adv_type, value):
        payload.extend(struct.pack("BB", len(value) + 1, adv_type))
        payload.extend(value)

    # Flags: BR/EDR not supported
    _append(_ADV_TYPE_FLAGS, b"\x04")
    if name:
        _append(_ADV_TYPE_NAME, name.encode())
    if services:
        for uuid in services:
            b = bytes(uuid)
            _append(_ADV_TYPE_UUID128_COMPLETE, b)

    if len(payload) > _ADV_MAX_PAYLOAD:
        raise ValueError("Advertising payload too large")
    return payload

# Nordic UART Service UUIDs
_UART_UUID      = bluetooth.UUID("6E400001-B5A3-F393-E0A9-E50E24DCCA9E")
_UART_TX        = (bluetooth.UUID("6E400003-B5A3-F393-E0A9-E50E24DCCA9E"), const(0x0010))
_UART_RX        = (bluetooth.UUID("6E400002-B5A3-F393-E0A9-E50E24DCCA9E"), const(0x0008))
_UART_SERVICE   = (_UART_UUID, (_UART_TX, _UART_RX))

_IRQ_CENTRAL_CONNECT    = const(1)
_IRQ_CENTRAL_DISCONNECT = const(2)
_IRQ_GATTS_WRITE        = const(3)

class BLEUART:
    def __init__(self, ble, name="OBO", rxbuf=100):
        self._ble = ble
        self._ble.active(True)
        self._ble.irq(self._irq)
        ((self._tx_handle, self._rx_handle),) = ble.gatts_register_services((_UART_SERVICE,))
        ble.gatts_set_buffer(self._rx_handle, rxbuf, True)
        self._connections = set()
        self._rx_buffer = bytearray()
        self._handler = None
        self._payload = advertising_payload(name=name, services=[_UART_UUID])
        self._advertise()

    def irq(self, handler):
        self._handler = handler

    def _irq(self, event, data):
        if event == _IRQ_CENTRAL_CONNECT:
            conn_handle, _, _ = data
            self._connections.add(conn_handle)
            print("Connected:", conn_handle)
        elif event == _IRQ_CENTRAL_DISCONNECT:
            conn_handle, _, _ = data
            self._connections.discard(conn_handle)
            print("Disconnected:", conn_handle)
            self._advertise()
        elif event == _IRQ_GATTS_WRITE:
            conn_handle, value_handle = data
            if conn_handle in self._connections and value_handle == self._rx_handle:
                self._rx_buffer += self._ble.gatts_read(self._rx_handle)
                if self._handler:
                    self._handler()

    def any(self):
        return len(self._rx_buffer)

    def read(self, size=None):
        if size is None or size > len(self._rx_buffer):
            size = len(self._rx_buffer)
        result = self._rx_buffer[:size]
        self._rx_buffer = self._rx_buffer[size:]
        return result

    def write(self, data):
        if isinstance(data, str):
            data = data.encode()
        for conn in self._connections:
            self._ble.gatts_notify(conn, self._tx_handle, data)

    def close(self):
        for conn in self._connections:
            self._ble.gap_disconnect(conn)
        self._connections.clear()

    def _advertise(self, interval_us=500000):
        print("Advertising as 'OBO'")
        self._ble.gap_advertise(interval_us, adv_data=self._payload)

def ble_car_demo():
    ble  = bluetooth.BLE()
    uart = BLEUART(ble, name="OBO")

    def on_rx():
        data = uart.read()
        if len(data) < 2: return
        cmd = chr(data[-1])
        if   cmd == 'F': oboCar.move_forward( speed=200)
        elif cmd == 'B': oboCar.move_backward(speed=200)
        elif cmd == 'L': oboCar.turn_left(   speed=200)
        elif cmd == 'R': oboCar.turn_right(  speed=200)
        else:            oboCar.stop()

    uart.irq(handler=on_rx)
    print("BLE RC started. Send F, B, L, R, STOP.")
    try:
        while True:
            uart.write("Ready\n")
            time.sleep(3)
    except KeyboardInterrupt:
        pass
    uart.close()
    print("BLE RC stopped.")

if __name__ == "__main__":
    ble_car_demo()
```


---

## Next Steps & Extensions

- Integrate a nicer RC-controller app UI (e.g. Dabble or custom mobile app).  
- Add speed controls or PWM feedback.  
- Extend to send sensor data back to the phone (battery level, distance sensor, etc.).  

---

## Troubleshooting

- **No “OBO” in BLE scan**: Ensure your board’s BLE radio is enabled and powered.  
- **Commands ignored**: Verify you’re sending ASCII ‘F’, ‘B’, ‘L’, ‘R’ (no extra bytes).  
- **Motors not moving**: Check your `obocar.py` wiring and power supply.  
```

That markdown snippet is ready to drop into your wiki. Just ensure `boot.py` and `obocar.py` live side-by-side on your board before running.