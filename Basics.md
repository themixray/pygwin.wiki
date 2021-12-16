## Create
Create window.
```python
pygwin.create(title=None,size=(0,0),icon=None, 
              resizable=False,noframe=False)
```
* **title** Window title
* **size** Window size
* **icon** Window icon path
* **resizable** Is window resizable.
* **noframe** Create window without frame.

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
## Events
```
Event                    Parameters
```
```
QUIT              
ACTIVEEVENT              gain, state
KEYDOWN                  key, mod, unicode, scancode
KEYUP                    key, mod, unicode, scancode
MOUSEMOTION              pos, rel, buttons, touch
MOUSEBUTTONUP            pos, button, touch
MOUSEBUTTONDOWN          pos, button, touch
JOYAXISMOTION            joy, instance_id, axis, value
JOYBALLMOTION            joy, instance_id, ball, rel
JOYHATMOTION             joy, instance_id, hat, value
JOYBUTTONUP              joy, instance_id, button
JOYBUTTONDOWN            joy, instance_id, button
VIDEORESIZE              size, w, h
VIDEOEXPOSE       
USEREVENT                code
AUDIODEVICEADDED         which, iscapture
AUDIODEVICEREMOVED       which, iscapture
FINGERMOTION             touch_id, finger_id, x, y, dx, dy
FINGERDOWN               touch_id, finger_id, x, y, dx, dy
FINGERUP                 touch_id, finger_id, x, y, dx, dy
MOUSEWHEEL               which, flipped, x, y, touch
MULTIGESTURE             touch_id, x, y, pinched, rotated, num_fingers
TEXTEDITING              text, start, length
TEXTINPUT                text
DROPBEGIN
DROPCOMPLETE
DROPFILE                 file
DROPTEXT                 text
MIDIIN
MIDIOUT
CONTROLLERDEVICEADDED    device_index
JOYDEVICEADDED           device_index
CONTROLLERDEVICEREMOVED  instance_id
JOYDEVICEREMOVED         instance_id
CONTROLLERDEVICEREMAPPED instance_id
WINDOWSHOWN           
WINDOWHIDDEN       
WINDOWEXPOSED         
WINDOWMOVED          
WINDOWRESIZED         
WINDOWSIZECHANGED     
WINDOWMINIMIZED      
WINDOWMAXIMIZED     
WINDOWRESTORED       
WINDOWENTER        
WINDOWLEAVE          
WINDOWFOCUSGAINED    
WINDOWFOCUSLOST       
WINDOWCLOSE          
WINDOWTAKEFOCUS        
WINDOWHITTEST          
```
## Ram limit
Set ram limit.
```python
pygwin.ramLimit(bytes)
```
* **bytes** Bytes

Returns **None**