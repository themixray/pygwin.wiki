## Move
Move console window
```python
pygwin.console.move(x, y)
```
* **x** Console x
* **y** Console y

Returns **None**
## Resize
Resize console window
```python
pygwin.console.resize(width,height)
```
* **width** Console width
* **height** Console height

Returns **None**
## Get size
Get console size
```python
pygwin.console.size
```
Returns **tuple**
## Get position
Get console position
```python
pygwin.console.position
```
Returns **tuple**
## Title
### Get title
Get console title
```python
pygwin.console.title
```
Returns **tuple**
### Set title
Set console title
```python
pygwin.console.title = title
```
* **title** Console title

Returns **None**
## Maximize
Maximize console size
```python
pygwin.console.maximize()
```
Returns **tuple**
## Minimize
Minimize console size
```python
pygwin.console.minimize()
```
Returns **tuple**
## Is visible
Check is console visible
```python
pygwin.console.visible
```
Returns **bool**
## Hide
Hide console window
```python
pygwin.console.hide()
```
Returns **None**
## Show
Show console window
```python
pygwin.console.show()
```
Returns **None**
## Focus
Focus console window
```python
pygwin.console.focus()
```
Returns **None**
## Unfocus
Unfocus console window
```python
pygwin.console.unfocus()
```
Returns **None**
## Screenshot
Screenshot console window
```python
pygwin.console.screenshot(path)
```
* **path** Destination path

Returns **str**