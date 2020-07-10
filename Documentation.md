# Methods
All request should be realized with the `POST` HTTP method.

# Arguments
---------
### `char`
Display character on screen using `write_char` method.
Accepted values: any `str` character.
#### Sub arguments
* `position` \
Accepted values: `int` in range 1 - 8. \
Default value: `1`.
---------
### `byte`
Display byte on screen using `set_byte` method.
Accepted values: any `int` byte in range 0 - 255.
#### Sub arguments
* `position` \
Accepted values: `int` in range 1 - 8. \
Default value: `1`.
---------
### `number`
Display number on screen using `write_number` method or if number is longer than 8 characters using `show_message` method
(`float` is converted to `str`). \
Accepted values: any `float` (rounded to `int`).
#### Sub arguments
* `position` \
Accepted values: `int` in range 1 - 8. \
Default value: `1`.
---------
### `text`
Display text on screen using `write_text` method or if text is longer than 8 characters using `show_message` method. \
Accepted values: any `str` type to display on screen.
#### 
---------
### `blinking_text`
Display text but using `write_blinking_text` method. \
Accepted values: any `str` type to display on screen. \
#### Sub arguments
* `delay_hide` \
Accepted values: any `float`. \
Default value: `0.4`. 
* `delay_show` \
Accepted values: any `float`. \
Default value: `0.4`. 
* `stop_after` \
Accepted values: any `int`. \
Default value: `5`.