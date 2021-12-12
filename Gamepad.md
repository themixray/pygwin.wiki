**[Original](https://github.com/themixray/gamepad_python)**
## Is pressed
Is button pressed
```python
pygwin.gamepad.isPressed(btn)
```
* **btn** Gamepad button

Returns **bool**
## Get pressed
Get buttons pressed
```python
pygwin.gamepad.getPressed()
```
Returns **dict**
## Joysticks
Gamepad joysticks
| **Direction** |  **X** |  **Y** |
|:-------------:|:------:|:------:|
|       Up      |    0   |  32767 |
|      Down     |    0   | -32767 |
|      Left     | -32767 |    0   |
|     Right     |  32767 |    0   |
### Left joystick
```python
pygwin.gamepad.leftJoystick
```
Returns **list**
### Right joystick
```python
pygwin.gamepad.rightJoystick
```
Returns **list**
## Reset
Reset gamepad
```python
pygwin.gamepad.reset()
```
Returns **None**
## Close
Close gamepad
```python
pygwin.gamepad.close()
```
Returns **None**