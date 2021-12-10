## Get pressed
**Aliases:** gprs, getbtns
            'getPosition':['gpos','getpos']}
Get buttons pressed.
```python
pygwin.mouse.getPressed()
```
Returns **dict**
## Is pressed
**Aliases:** isprs, btnprs

Is button pressed.
```python
pygwin.mouse.isPressed(x)
```
* **x** Button name (left/middle/right)

Returns **bool**
## Get position
**Aliase:** gpos

Get mouse position.
```python
pygwin.mouse.getPosition()
```
Returns **tuple**
## Set position
**Aliases:** spos, setpos, move

Set mouse position.
```python
pygwin.mouse.setPosition((x,y))
```
* **x** Mouse x
* **y** Mouse y

Returns **None**
## Set visible
Set mouse visible.
```python
pygwin.mouse.setVisible(x)
```
* **x** Make cursor visible

Returns **None**
## Get visible
Is mouse visible.
```python
pygwin.mouse.getVisible()
```
Returns **bool**
## Set cursor
Set mouse cursor.
```python
pygwin.mouse.setCursor(constant)
pygwin.mouse.setCursor(size,hotspot,xormasks,andmasks)
```
* **constant** Cursor constant
* **size** Cursor size
* **hotspot** Cursor hotspot
* **xormasks** Cursor xormasks
* **andmasks** Cursor andmasks

Returns **None**
## Get cursor
Get mouse cursor.
```python
pygwin.mouse.getCursor()
```
Returns **(size,hotspot,xormasks,andmasks)**