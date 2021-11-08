## Init
Initialization a tray
```python
tray(tooltip, iconpath)
```
* **tooltip** Tray tooltip.
* **iconpath** Tray icon path.

Returns **tray**
## Start
Start tray loop
```python
tray.start(thread=True)
```
* **thread** Start in a new thread.

Returns **None**
## Stop
Stop tray loop
```python
tray.stop()
```
Returns **None**
## Set icon
Set tray icon
```python
tray.setIcon(path)
```
* **path** Icon path.

Returns **None**
## Set tooltip
Set tray tooltip
```python
tray.setTooltip(tooltip)
```
* **tooltip** Tray tooltip.

Returns **None**
## Add command
Add command menu
```python
tray.addCommand(text, func=None)
```
* **text** Command label.
* **func** Command func.

Returns **None**
## Add separator
Add separator menu
```python
tray.addSeparator()
```
Returns **None**
## Callback on LMBC
Callback on left mouse button
```python
tray.onLeftMouseButton
```
Returns **function**