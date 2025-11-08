<a id="clear"></a>

# clear

Clear EEPROM command.

<a id="clear.clear"></a>

#### clear

```python
def clear()
```

Clear the EEPROM.

<a id="delete"></a>

# delete

Delete screen command.

<a id="delete.delete_screen"></a>

#### delete\_screen

```python
def delete_screen(n)
```

Delete a screen from the EEPROM.

<a id="send_image"></a>

# send\_image

Send image/animation commands to the device.

<a id="send_image.send_png"></a>

#### send\_png

```python
def send_png(path_or_hex)
```

Send a PNG image to the device.

<a id="send_image.send_animation"></a>

#### send\_animation

```python
def send_animation(path_or_hex)
```

Send a GIF animation to the device.

<a id="send_text"></a>

# send\_text



<a id="send_text.encode_text"></a>

#### encode\_text

```python
def encode_text(text: str, matrix_height: int, color: str, font: str,
                font_offset: tuple[int, int], font_size: int) -> str
```

Encode text to be displayed on the device.

**Arguments**:

- `text` _str_ - The text to encode.
- `matrix_height` _int_ - The height of the LED matrix.
- `color` _str_ - The color in hex format (e.g., 'ffffff').
- `font` _str_ - The font name to use.
- `font_offset` _tuple[int, int]_ - The (x, y) offset for the font.
- `font_size` _int_ - The font size.
  

**Returns**:

- `str` - The encoded text as a hexadecimal string.

<a id="send_text.send_text"></a>

#### send\_text

```python
def send_text(text,
              rainbow_mode=0,
              animation=0,
              save_slot=1,
              speed=80,
              color="ffffff",
              font="default",
              font_offset_x=0,
              font_offset_y=0,
              font_size=0,
              matrix_height=16)
```

Send a text to the device with configurable parameters.

**Arguments**:

- `text` _str_ - The text to send.
- `rainbow_mode` _int, optional_ - Rainbow mode (0-9). Defaults to 0.
- `animation` _int, optional_ - Animation type (0-7, except 3 and 4). Defaults to 0.
- `save_slot` _int, optional_ - Save slot (1-10). Defaults to 1.
- `speed` _int, optional_ - Animation speed (0-100). Defaults to 80.
- `color` _str, optional_ - Text color in hex. Defaults to "ffffff".
- `font` _str, optional_ - Font name. Defaults to "default".
- `font_offset_x` _int, optional_ - Font X offset. Defaults to 0.
- `font_offset_y` _int, optional_ - Font Y offset. Defaults to 0.
- `font_size` _int, optional_ - Font size. Defaults to 0 (auto).
- `matrix_height` _int, optional_ - Matrix height. Defaults to 16.
  

**Returns**:

- `bytes` - Encoded command to send to the device.
  

**Raises**:

- `ValueError` - If an invalid animation is selected or parameters are out of range.

<a id="set_brightness"></a>

# set\_brightness

Set brightness command.

<a id="set_brightness.set_brightness"></a>

#### set\_brightness

```python
def set_brightness(value)
```

Set the brightness of the device.

<a id="set_clock_mode"></a>

# set\_clock\_mode



<a id="set_clock_mode.set_clock_mode"></a>

#### set\_clock\_mode

```python
def set_clock_mode(style=1, date="", show_date=True, format_24=True)
```

Set the clock mode of the device.

<a id="set_fun_mode"></a>

# set\_fun\_mode

<a id="set_fun_mode.set_fun_mode"></a>

#### set\_fun\_mode

```python
def set_fun_mode(value=False)
```

Set the DIY Fun Mode (Drawing Mode).

<a id="set_fun_mode.set_pixel"></a>

#### set\_pixel

```python
def set_pixel(x, y, color)
```

Set the color of a specific pixel.

<a id="set_orientation"></a>

# set\_orientation

<a id="set_orientation.set_orientation"></a>

#### set\_orientation

```python
def set_orientation(orientation=0)
```

Set the orientation of the device.

<a id="set_power"></a>

# set\_power

Set power command.

<a id="set_power.led_off"></a>

#### led\_off

```python
def led_off()
```

Turn the LED off.

<a id="set_power.led_on"></a>

#### led\_on

```python
def led_on()
```

Turn the LED on.

<a id="set_rhythm_mode"></a>

# set\_rhythm\_mode



<a id="set_rhythm_mode.set_rhythm_mode"></a>

#### set\_rhythm\_mode

```python
def set_rhythm_mode(style=0,
                    l1="0",
                    l2="0",
                    l3="0",
                    l4="0",
                    l5="0",
                    l6="0",
                    l7="0",
                    l8="0",
                    l9="0",
                    l10="0",
                    l11="0")
```

Set the rhythm mode of the device.

**Arguments**:

- `style`: The style of the rhythm mode (0-4).
- `l1`: Level 1 (0-15).
- `l2`: Level 2 (0-15).
- `l3`: Level 3 (0-15).
- `l4`: Level 4 (0-15).
- `l5`: Level 5 (0-15).
- `l6`: Level 6 (0-15).
- `l7`: Level 7 (0-15).
- `l8`: Level 8 (0-15).
- `l9`: Level 9 (0-15).
- `l10`: Level 10 (0-15).
- `l11`: Level 11 (0-15).

**Returns**:

Byte sequence to set the rhythm mode.

<a id="set_rhythm_mode.set_rhythm_mode_2"></a>

#### set\_rhythm\_mode\_2

```python
def set_rhythm_mode_2(style=0, t=0)
```

Set the rhythm mode of the device (alternative version).

**Arguments**:

- `style`: The style of the rhythm mode (0-4).
- `t`: Animation time (0-7).

**Returns**:

Byte sequence to set the rhythm mode.

<a id="set_time"></a>

# set\_time



<a id="set_time.set_time"></a>

#### set\_time

```python
def set_time(hour=None, minute=None, second=None)
```

Set the time of the device. If no time is provided, it uses the current system time.

<a id="__init__"></a>

# \_\_init\_\_

