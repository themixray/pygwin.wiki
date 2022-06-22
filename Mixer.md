## Sound
### Init
Initialization a sound.
```python
pygwin.mixer.sound(path)
```
* **path** Sound path

Returns **sound**
### Play
Play sound.
```python
sound.play()
```
Returns **None**
### Stop
Stop sound.
```python
sound.stop()
```
Returns **None**
### Length
Get sound length.
```python
sound.length
```
Returns **int**
### Volume
#### Get volume
Get sound volume.
```python
sound.volume
```
Returns **int**
#### Set volume
Set sound volume.
```python
sound.volume = volume
```
* **volume** Sound volume

Returns **int**
## Music
### Init
Initialization a music.
```python
pygwin.mixer.music(path)
```
* **path** Music path

Returns **music**
### Play
Play music.
```python
music.play(loops=0)
```
* **loops** Music loops

Returns **None**
### Stop
Stop music.
```python
music.stop()
```
Returns **None**
### Restart
Restart music.
```python
music.restart()
```
Returns **None**
### Pause
Pause music.
```python
music.pause()
```
Returns **None**
### Release
Release music.
```python
music.release()
```
Returns **None**
### Queue
Queue music.
```python
music.queue()
```
Returns **None**
### Volume
#### Get volume
Get music volume.
```python
music.volume
```
Returns **int**
#### Set volume
Set music volume.
```python
music.volume = volume
```
* **volume** Music volume

Returns **int**
### Position
#### Get position
Get music position.
```python
music.pos
```
Returns **int**
#### Set position
Set music position.
```python
music.pos = pos
```
* **pos** Music position

Returns **int**

# EXCEPTION
IF YOU GOT A PYDUB'S EXCEPTION,
SET `pygwin.mixer.ffmpeg` TO `PATH TO FFMPEG.EXE`