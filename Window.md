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