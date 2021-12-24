## Get pressed
**Aliases:** gprs, getkeys

Get keys pressed.
```python
pygwin.keyboard.getPressed()
```
Returns **dict**
## Is pressed
**Aliases:** isprs, keyprs

Is key pressed.
```python
pygwin.keyboard.isPressed(key)
```
* **key** Key name

Returns **bool**
## Is pressed by ID
**Aliases:** isprsid, idkeyprs

Is key pressed.
```python
pygwin.keyboard.isPressedByID(id)
```
* **id** Key ID

Returns **bool**
## Constans
```
Constant       ASCII   Description       ID
```
```
K_BACKSPACE    \b      backspace         8
K_TAB          \t      tab               9
K_CLEAR                clear             1073741980
K_RETURN       \r      return            13
K_PAUSE                pause             1073741896
K_ESCAPE       ^[      escape            27
K_SPACE                space             32
K_EXCLAIM      !       exclaim           33
K_QUOTEDBL     "       quotedbl          34
K_HASH         #       hash              35
K_DOLLAR       $       dollar            36
K_AMPERSAND    &       ampersand         38
K_QUOTE                quote             39
K_LEFTPAREN    (       left parenthesis  40
K_RIGHTPAREN   )       right parenthesis 41
K_ASTERISK     *       asterisk          42
K_PLUS         +       plus sign         43
K_COMMA        ,       comma             44
K_MINUS        -       minus sign        45
K_PERIOD       .       period            46
K_SLASH        /       forward slash     47
K_0            0       0                 48
K_1            1       1                 49
K_2            2       2                 50
K_3            3       3                 51
K_4            4       4                 52
K_5            5       5                 53
K_6            6       6                 54
K_7            7       7                 55
K_8            8       8                 56
K_9            9       9                 57
K_COLON        :       colon             58
K_SEMICOLON    ;       semicolon         59
K_LESS         <       less-than sign    60
K_EQUALS       =       equals sign       61
K_GREATER      >       greater-than sign 62
K_QUESTION     ?       question mark     63
K_AT           @       at                64
K_LEFTBRACKET  [       left bracket      91
K_BACKSLASH    \       backslash         92
K_RIGHTBRACKET ]       right bracket     93
K_CARET        ^       caret             94
K_UNDERSCORE   _       underscore        95
K_BACKQUOTE    `       grave             96
K_a            a       a                 97
K_b            b       b                 98
K_c            c       c                 99
K_d            d       d                 100
K_e            e       e                 101
K_f            f       f                 102
K_g            g       g                 103
K_h            h       h                 104
K_i            i       i                 105
K_j            j       j                 106
K_k            k       k                 107
K_l            l       l                 108
K_m            m       m                 109
K_n            n       n                 110
K_o            o       o                 111
K_p            p       p                 112
K_q            q       q                 113
K_r            r       r                 114
K_s            s       s                 115
K_t            t       t                 116
K_u            u       u                 117
K_v            v       v                 118
K_w            w       w                 119
K_x            x       x                 120
K_y            y       y                 121
K_z            z       z                 122
K_DELETE               delete            127
K_KP0                  keypad 0          1073741922
K_KP1                  keypad 1          1073741913
K_KP2                  keypad 2          1073741914
K_KP3                  keypad 3          1073741915
K_KP4                  keypad 4          1073741916
K_KP5                  keypad 5          1073741917
K_KP6                  keypad 6          1073741918
K_KP7                  keypad 7          1073741919
K_KP8                  keypad 8          1073741920
K_KP9                  keypad 9          1073741921
K_KP_PERIOD    .       keypad period     1073741923
K_KP_DIVIDE    /       keypad divide     1073741908
K_KP_MULTIPLY  *       keypad multiply   1073741909
K_KP_MINUS     -       keypad minus      1073741910
K_KP_PLUS      +       keypad plus       1073741911
K_KP_ENTER     \r      keypad enter      1073741912
K_KP_EQUALS    =       keypad equals     1073741927
K_UP                   up arrow          1073741906
K_DOWN                 down arrow        1073741905
K_RIGHT                right arrow       1073741903
K_LEFT                 left arrow        1073741904
K_INSERT               insert            1073741897
K_HOME                 home              1073741898
K_END                  end               1073741901
K_PAGEUP               page up           1073741899
K_PAGEDOWN             page down         1073741902
K_F1                   F1                1073741882
K_F2                   F2                1073741883
K_F3                   F3                1073741884
K_F4                   F4                1073741885
K_F5                   F5                1073741886
K_F6                   F6                1073741887
K_F7                   F7                1073741888
K_F8                   F8                1073741889
K_F9                   F9                1073741890
K_F10                  F10               1073741891
K_F11                  F11               1073741892
K_F12                  F12               1073741893
K_F13                  F13               1073741928
K_F14                  F14               1073741929
K_F15                  F15               1073741930
K_NUMLOCK              numlock           1073741907
K_CAPSLOCK             capslock          1073741881
K_SCROLLOCK            scrollock         1073741895
K_RSHIFT               right shift       1073742053
K_LSHIFT               left shift        1073742049
K_RCTRL                right control     1073742052
K_LCTRL                left control      1073742048
K_RALT                 right alt         1073742054
K_LALT                 left alt          1073742050
K_RMETA                right meta        1073742055
K_LMETA                left meta         1073742051
K_LSUPER               left Windows key  1073742051
K_RSUPER               right Windows key 1073742055
K_MODE                 mode shift        1073742081
K_HELP                 help              1073741941
K_PRINT                print screen      1073741894
K_SYSREQ               sysrq             1073741978
K_BREAK                break             1073741896
K_MENU                 menu              1073741942
K_POWER                power             1073741926
```