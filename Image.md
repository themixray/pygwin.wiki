## Load
Load image.
```python
pygwin.image.load(path)
```
* **path** Path to the image.

Returns **surface**/**list**
## Save
Save surface to the image.
```python
pygwin.image.save(surface, dest)
```
* **surface** Surface.
* **dest** Destination path.

Returns **None**
## To bytes
Surface to bytes.
```python
pygwin.image.toBytes(surface)
```
* **surface** Surface.

Returns **bytes**
## From bytes
Surface from string.
```python
pygwin.image.fromBytes(string)
```
* **string** Bytes.

Returns **surface**