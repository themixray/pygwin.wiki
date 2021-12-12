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

<table>
<thead>
  <tr>
    <th colspan="3"><span style="font-weight:bold">Direction Table</span></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><span style="font-weight:bold">Direction</span></td>
    <td><span style="font-weight:bold">X</span></td>
    <td><span style="font-weight:bold">Y</span></td>
  </tr>
  <tr>
    <td>Up</td>
    <td>0</td>
    <td>32767</td>
  </tr>
  <tr>
    <td>Down</td>
    <td>0</td>
    <td>-32767</td>
  </tr>
  <tr>
    <td>Left</td>
    <td>-32767</td>
    <td>0</td>
  </tr>
  <tr>
    <td>Right</td>
    <td>32767</td>
    <td>0</td>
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