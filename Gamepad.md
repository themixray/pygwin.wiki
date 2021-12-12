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

<table align="center">
<thead>
  <tr>
    <th colspan="3"><span style="font-weight:bold">Direction Table</span></th>
  </tr>
  <tr>
    <th><span style="font-weight:bold">Direction</span></td>
    <th><span style="font-weight:bold">X</span></td>
    <th><span style="font-weight:bold">Y</span></td>
  </tr>
</thead>
<tbody>
  <tr>
    <td align="center"><b>Up</b></td>
    <td align="center">0</td>
    <td align="center">32767</td>
  </tr>
  <tr>
    <td align="center"><b>Down</b></td>
    <td align="center">0</td>
    <td align="center">-32767</td>
  </tr>
  <tr>
    <td align="center"><b>Left</b></td>
    <td align="center">-32767</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td align="center"><b>Right</b></td>
    <td align="center">32767</td>
    <td align="center">0</td>
  </tr>
</tbody>
</table>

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