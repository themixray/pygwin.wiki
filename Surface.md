## Init
Initialization a surface.
```python
pygwin.surface((width,height))
```
* **width** Surface width
* **height** Surface height

Returns **surface**
## Get pixels
Get surface's color pixels.
```python
surface.pixels
surface.pixels[x][y]
```
Returns **list**
## Get pixel color
Get color from pixel.
```python
surface.getPixel(x, y)
```
* **x** Pixel x
* **y** Pixel y

Returns **tuple**
## Set pixel color
Set color to pixel.
```python
surface.setPixel(x, y, color)
```
* **x** Pixel x
* **y** Pixel y
* **color** Pixel color

Returns **None**
## Get size
Get surface size.
```python
surface.size
```
Returns **tuple**
## Create rect
Create rect for the surface.
```python
surface.rect(x, y, center=[])
```
* **x** Surface x
* **y** Surface y
* **center** Center surface at...

Returns **rect**