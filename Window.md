**This class inherits the [surface](https://github.com/themixray/pygwin/wiki/Surface) class.**
## Create
[Create window.](https://github.com/themixray/pygwin/wiki/Basics#create)
## Close
Close window.
```python
win.close()
```
Returns **None**
## Update
Update window.
```python
win.update(fps=-1)
```
* **fps** Frames per second

Returns **win**
## Title
### Set title
Set window title.
```python
win.title = title
```
* **title** Window title

Returns **None**
### Get title
Get window title.
```python
win.title
```
Returns **str**
## Size
### Resize
Set window size.
```python
win.size = (width, height)
```
* **width** Window width
* **height** Window height

Returns **None**
### Get size
Get window size.
```python
win.size
```
Returns **tuple**
## Set icon
Set window icon.
```python
win.icon(path)
```
* **path** Path to window icon.

Returns **None**
## Fullscreen
Toogle window fullscreen.
```python
win.fullscreen()
```
Returns **None**
## Get fps
Get window fps.
```python
win.fps
win.rawFps
```
Returns **int**/**float**
## Get HWND
Get window HWND.
```python
win.hwnd
```
Returns **int**
## Move
[**Example**](https://github.com/themixray/pygwin/blob/main/examples/window-move.py)

Move window
```python
win.move(x, y)
```
* **x** Window x
* **y** Window y

Returns **None**
## Get position
Get window position
```python
win.position
```
Returns **tuple**
## Is visible
Check is window visible
```python
win.visible
```
Returns **bool**
## Hide
Hide window
```python
win.hide()
```
Returns **None**
## Show
Show window
```python
win.show()
```
Returns **None**
## Focus
Focus window
```python
win.focus()
```
Returns **None**
## Unfocus
Unfocus window
```python
win.unfocus()
```
Returns **None**
## Screenshot
Screenshot window
```python
win.screenshot(path)
```
* **path** Destination path

Returns **str**
## Tray
Get window tray.

**This variable will not exist if the icon is not specified when creating win.**
```python
win.tray
```
Returns **tray**
## Deny drag
Prohibit dragging the window.
```python
win.denyDrag()
```
Returns **None**
## Allow drag
Allow dragging the window.
```python
win.allowDrag()
```
Returns **None**