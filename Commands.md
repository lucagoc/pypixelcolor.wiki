<a id="clear"></a>

# clear

<a id="clear.clear"></a>

#### clear

```python
def clear()
```

Clears the EEPROM.

<a id="delete"></a>

# delete

<a id="delete.delete"></a>

#### delete

```python
def delete(n: int)
```

Delete a specific screen by its index.

**Arguments**:

- `n` - Index of the screen to delete.

**Returns**:

  A SendPlan to delete the specified screen.

<a id="set_brightness"></a>

# set\_brightness

<a id="set_brightness.set_brightness"></a>

#### set\_brightness

```python
def set_brightness(level: int)
```

Set the brightness of the device.

**Arguments**:

- `level` _int_ - Brightness level (0-100).

<a id="set_clock_mode"></a>

# set\_clock\_mode

<a id="set_clock_mode.set_clock_mode"></a>

#### set\_clock\_mode

```python
def set_clock_mode(style: int = 1,
                   date="",
                   show_date: bool = True,
                   format_24: bool = True)
```

Set the clock mode of the device.

**Arguments**:

- `style` _int, optional_ - The clock style (0-8). Defaults to 1.
- `date` _str, optional_ - The date to display (DD/MM/YYYY). Defaults to today.
- `show_date` _bool, optional_ - Whether to show the date. Defaults to True.
- `format_24` _bool, optional_ - Whether to use 24-hour format. Defaults to True.
  

**Returns**:

- `bytes` - Encoded command to send to the device.

<a id="set_fun_mode"></a>

# set\_fun\_mode

<a id="set_fun_mode.set_fun_mode"></a>

#### set\_fun\_mode

```python
def set_fun_mode(enable: bool = False)
```

Enable or disable fun mode.

**Arguments**:

- `enable` - Boolean or equivalent, enables (True) or disables (False) fun mode.

**Returns**:

  A SendPlan to enable/disable fun mode.

<a id="set_fun_mode.set_pixel"></a>

#### set\_pixel

```python
def set_pixel(x: int,
              y: int,
              color: str,
              device_info: Optional[DeviceInfo] = None)
```

Defines the color of a specific pixel.

**Arguments**:

- `x` - X coordinate of the pixel (0-...).
- `y` - Y coordinate of the pixel (0-...).
- `color` - Color in hexadecimal format (e.g., 'FF0000' for red).

**Returns**:

  A SendPlan to define the color of the pixel.

<a id="set_orientation"></a>

# set\_orientation

<a id="set_orientation.set_orientation"></a>

#### set\_orientation

```python
def set_orientation(orientation: int = 0)
```

Set the orientation of the device.

**Arguments**:

- `orientation` _int_ - The orientation value to set (0-3).
  

**Returns**:

- `SendPlan` - The command plan to set the orientation.

<a id="set_power"></a>

# set\_power

<a id="set_power.set_power"></a>

#### set\_power

```python
def set_power(on: bool = True)
```

Set the power state of the device.

**Arguments**:

- `on` - True to turn on, False to turn off.

**Returns**:

  A SendPlan to set the power state.

<a id="set_rhythm_mode"></a>

# set\_rhythm\_mode

<a id="set_rhythm_mode.set_rhythm_mode"></a>

#### set\_rhythm\_mode

```python
def set_rhythm_mode(style=0,
                    l1: int = 0,
                    l2: int = 0,
                    l3: int = 0,
                    l4: int = 0,
                    l5: int = 0,
                    l6: int = 0,
                    l7: int = 0,
                    l8: int = 0,
                    l9: int = 0,
                    l10: int = 0,
                    l11: int = 0)
```

Set the rhythm mode of the device.

**Arguments**:

- `style` _int_ - The style of the rhythm mode (0-4).
- `l1` _int_ - Level 1 (0-15).
- `l2` _int_ - Level 2 (0-15).
- `l3` _int_ - Level 3 (0-15).
- `l4` _int_ - Level 4 (0-15).
- `l5` _int_ - Level 5 (0-15).
- `l6` _int_ - Level 6 (0-15).
- `l7` _int_ - Level 7 (0-15).
- `l8` _int_ - Level 8 (0-15).
- `l9` _int_ - Level 9 (0-15).
- `l10` _int_ - Level 10 (0-15).
- `l11` _int_ - Level 11 (0-15).
  

**Returns**:

- `bytes` - Byte sequence for the command payload used to set the rhythm mode.
  

**Raises**:

- `ValueError` - If ``style`` is not in 0..4 or any level is not in 0..15.

<a id="set_rhythm_mode.set_rhythm_mode_2"></a>

#### set\_rhythm\_mode\_2

```python
def set_rhythm_mode_2(style: int = 0, t: int = 0)
```

Set the rhythm mode of the device (alternative version).

**Arguments**:

- `style` _int_ - The style of the rhythm mode. Allowed values are 0 or 1.
- `t` _int_ - Animation time (0-7).
  

**Returns**:

- `bytes` - Byte sequence for the command payload used to set the rhythm mode.
  

**Raises**:

- `ValueError` - If ``style`` is not in 0..1 or ``t`` is not in 0..7.

<a id="set_time"></a>

# set\_time

<a id="set_time.set_time"></a>

#### set\_time

```python
def set_time(hour: Optional[int] = None,
             minute: Optional[int] = None,
             second: Optional[int] = None)
```

Set the device time.
Note : Command is the same as get_device_info.

**Arguments**:

- `hour` - Hour to set (0-23). If None, uses current hour.
- `minute` - Minute to set (0-59). If None, uses current minute.
- `second` - Second to set (0-59). If None, uses current second.
  

**Returns**:

  A SendPlan to set the device time.

<a id="__init__"></a>

# \_\_init\_\_

<a id="send_image"></a>

# send\_image

<a id="send_image.send_image"></a>

#### send\_image

```python
def send_image(path_or_hex: Union[str, Path],
               fit_mode: str = 'crop',
               device_info: Optional[DeviceInfo] = None)
```

Send an image or animation.
Supports:
- .png, .webp, .jpg, .jpeg, .bmp, .tiff (static)
- .gif (animated)
- Raw hexadecimal strings (PNG or GIF) and RGB stream files (needs to be same size as device)

**Arguments**:

- `path_or_hex` - Either a file path (str/Path) or hexadecimal string.
- `device_info` - Device information (injected automatically by DeviceSession).
- `fit_mode` - Resize mode - 'crop' (default) or 'fit'.
  'crop' will fill the entire target area and crop excess.
  'fit' will fit the entire image with black padding.
  

**Returns**:

  A SendPlan for sending the image/animation.
  

**Notes**:

  If device_info is available, the image will be automatically resized
  to match the target device dimensions if necessary.

<a id="send_text"></a>

# send\_text

<a id="send_text.get_font_path"></a>

#### get\_font\_path

```python
def get_font_path(font_name: str) -> str
```

Get the path to the font directory or file.

<a id="send_text.charimg_to_hex_string"></a>

#### charimg\_to\_hex\_string

```python
def charimg_to_hex_string(img: Image.Image) -> tuple[bytes, int]
```

Convert a character image to a bytes representation (one line after another).

**Returns**:

- `tuple` - (bytes_data, char_width)

<a id="send_text.char_to_hex"></a>

#### char\_to\_hex

```python
def char_to_hex(character: str, char_size: int, font_offset: tuple[int, int],
                font: str, font_size: int) -> tuple[Optional[bytes], int]
```

Convert a character to its hexadecimal representation.

**Arguments**:

- `character` _str_ - The character to convert.
- `text_size` _int_ - The size of the text (height of the matrix).
- `font_offset` _tuple[int, int]_ - The (x, y) offset for the font.
- `font` _str_ - The font name to use.
  

**Returns**:

- `tuple` - (hex_string, char_width)

<a id="send_text.send_text"></a>

#### send\_text

```python
def send_text(text: str,
              rainbow_mode: int = 0,
              animation: int = 0,
              save_slot: int = 0,
              speed: int = 80,
              color: str = "ffffff",
              font: Union[Font, str] = Font.CUSONG,
              font_size: Optional[int] = None,
              font_offset: Optional[Optional[tuple[int, int]]] = None,
              char_height: Optional[int] = None,
              device_info: Optional[DeviceInfo] = None)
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
- `text_size` _int, optional_ - Text size. Auto-detected from device_info if not specified.
- `device_info` _DeviceInfo, optional_ - Device information (injected automatically by DeviceSession).
  

**Returns**:

- `bytes` - Encoded command to send to the device.
  

**Raises**:

- `ValueError` - If an invalid animation is selected or parameters are out of range.

