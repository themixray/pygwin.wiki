## Create
Create window.
```python
pygwin.create(title=None, size=(0,0), icon=None)
```
* **title** Window title
* **size** Window size
* **icon** Window icon path

Returns **win**
## Close
Close library.
```python
pygwin.close()
```
Returns **None**
## Get events
Get events.
```python
pygwin.getEvents()
```
Returns **list**
## Ram limit
Set ram limit.
```python
pygwin.ramLimit(bytes)
```
* **bytes** Bytes

Returns **None**