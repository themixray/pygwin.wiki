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