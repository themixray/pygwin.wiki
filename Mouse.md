## Get pressed
**Aliases:** gprs, getbtns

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
## Cursors
```
Constant                         Description
```
```
pygame.SYSTEM_CURSOR_HAND        hand
pygame.SYSTEM_CURSOR_WAIT        wait
pygame.SYSTEM_CURSOR_ARROW       arrow
pygame.SYSTEM_CURSOR_IBEAM       i-beam
pygame.SYSTEM_CURSOR_CROSSHAIR   crosshair
pygame.SYSTEM_CURSOR_NO          slashed circle or crossbones
pygame.SYSTEM_CURSOR_SIZEWE      double arrow pointing west and east
pygame.SYSTEM_CURSOR_SIZENS      double arrow pointing north and south
pygame.SYSTEM_CURSOR_WAITARROW   small wait cursor (or wait if not available)
pygame.SYSTEM_CURSOR_SIZENWSE    double arrow pointing northwest and southeast
pygame.SYSTEM_CURSOR_SIZENESW    double arrow pointing northeast and southwest
pygame.SYSTEM_CURSOR_SIZEALL     four pointed arrow pointing north, south, east, and west
```
## Get cursor
Get mouse cursor.
```python
pygwin.mouse.getCursor()
```
Returns **(size,hotspot,xormasks,andmasks)**