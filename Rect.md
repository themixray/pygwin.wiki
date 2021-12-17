## Init
Initialization a rect.
```python
pygwin.rect(x,y,w,h)
```
* **x** Rect x
* **y** Rect y
* **w** Rect width
* **h** Rect height

Returns **rect**
## Structure
![Structure](https://media.discordapp.net/attachments/899333770975543326/921439731957530664/rect-structure.png?width=891&height=676) 
## Collide
Is collide rect.
```python
rect.collide(x)
```
* **x** Rect.

Returns **bool**
## Contains
Is contains position.
```python
rect.contains(x, y)
```
* **x** x.
* **y** y.

Returns **bool**
## Get pos
```python
rect[:2]
```
Returns **list**
## Get size
```python
rect[2:]
```
Returns **list**
## Parameters
```python
rect.x == rect.left
rect.y == rect.up

rect.r == rect.right
rect.d == rect.down

rect.w == rect.width
rect.h == rect.height

rect.c == rect.center
rect.c == rect.middle
rect.c == (rect.cx,rect.cy)
```