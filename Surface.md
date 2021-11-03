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

Returns **surface**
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
## Copy
Copy surface.
```python
surface.copy()
```
Returns **surface**
## Fill
Fill surface.
```python
surface.fill(color)
```
* **color** Fill color

Returns **surface**
## Blit
Blit surface to surface.
```python
surface.blit(surf, (x, y))
```
* **x** Surface x
* **x** Surface x
* **surf** Surface or String

Returns **surface**
## Crop
Crop surface.
```python
surface.crop(rect)
```
* **rect** Rect

Returns **surface**
## Scale
Scale surface.
```python
surface.scale(size)
```
* **size** size

Returns **surface**
## Rotate
Rotate surface.
```python
surface.rotate(angle)
```
* **angle** Degree of rotation

Returns **surface**
## Flip
Flip surface.
```python
surface.flip(x, y)
```
* **x** Flip horizontally
* **y** Flip vertically

Returns **surface**
## Blur
Blur surface.
```python
surface.blur(amt)
```
* **amt** The power of blurring

Returns **surface**
## Draw
Draw on the surface
### Rect
```python
surface.draw.rect(color,rect,
         width=0,borderRadius=0,
         borderTopLeftRadius=-1,
         borderTopRightRadius=-1,
         borderBottomLeftRadius=-1,
         borderBottomRightRadius=-1)
```
* **color** Rect color
* **rect** Rect
* **width** Rect border width
* **borderRadius** Rect border radius
* **borderTopLeftRadius** Rect top left border radius
* **borderTopRightRadius** Rect top right border radius
* **borderBottomLeftRadius** Rect bottom left border radius
* **borderBottomRightRadius** Rect bottom right border radius

Returns **surface**
### Polygon
```python
surface.draw.polygon(color,points,width=0)
```
* **color** Polygon color
* **points** List of positions
* **width** Polygon border width

Returns **surface**
### Circle
```python
surface.draw.circle(color,center,
                   radius,width=0,
                   drawTopLeft=None,
                   drawTopRight=None,
                   drawBottomLeft=None,
                   drawBottomRight=None)
```
* **color** Circle color
* **center** Center position
* **radius** Circle radius
* **drawTopLeft** Draw top left
* **drawTopRight** Draw top right
* **drawBottomLeft** Draw bottom left
* **drawBottomRight** Draw bottom right

Returns **surface**
### Ellipse
```python
surface.draw.ellipse(color,rect,width=0)
```
* **color** Ellipse color
* **rect** Rect
* **width** Ellipse border width

Returns **surface**
### Line
```python
surface.draw.line(color,start,end,width=1)
```
* **color** Line color
* **start** Start position
* **end** End position
* **width** Line width

Returns **surface**
### Arc
```python
surface.draw.arc(color,rect,startAngle,
                 stopAngle,width=1)
```
* **color** Arc color
* **rect** Rect
* **startAngle** Start angle
* **stopAngle** Stop angle
* **width** Arc width

Returns **surface**