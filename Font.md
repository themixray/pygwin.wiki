## Font
### Init
Initialization a font
```python
pygwin.font.font(path)
```
Returns **font**
### Render
Render the font
```python
font.render(text,size,color,newLineSpace=5,
            italic=False,bold=False,underline=False)
```
Returns **surface**
### Size
Render the font
```python
font.size(text,size,color,newLineSpace=5,
            italic=False,bold=False,underline=False)
```
Returns **tuple**
## System Font
```python
pygwin.font.sysFont(name)
```
Returns **font**
## Default Font
```python
pygwin.font.defaultFont
```
Returns **font**