Whilst you can create many of your own observables, there are a lot of observables already available in the environment that give you access and control over input, output and configuration. This page documents the most significant observables that you are likely to find useful in developing models in JS-Eden.

In the observables listed below, * and and square brackets indicate some custom changeable part of the observable name depending on what is available in your copy of the environment.

## View Configuration
Each window on the screen, called a _view_, has many observables to control its position, size and appearance. Some observables are common to all views, and others are specific to the type of view. Note that `[name]` refers to the view/windows name.

### All Views
* `_view_[name]_title`
* `_view_[name]_x`
* `_view_[name]_y`
* `_view_[name]_width`
* `_view_[name]_height`
* `_view_[name]_type`
* `_view_[name]_visibility`

### Script Views
* `_view_[name]_agent`
* `_view_[name]_showtabs`
* `_view_[name]_script`
* `_view_[name]_file`
* `_view_[name]_override`
* `_view_[name]_next`
* `_view_[name]_prev`
* `_view_[name]_showbuttons`
* `_view_[name]_tabs`
* `_view_[name]_zoom`

### Canvas Views
* `_view_[name]_observable`
* `_view_[name]_background_colour`
* `_view_[name]_zoom`
* `_view_[name]_canvas_right`
* `_view_[name]_canvas_bottom`

### Symbol Lists
* `_view_[name]_search_lang`

## Input Devices

### Mouse
* `mouseDownZone`
* `mouseButton`
* `mouseButtons`
* `mouseCapture`
* `mouseCaptured`
* `mouseContextMenuEnabled`
* `mouseDoubleClicks`
* `mouseDown`
* `mouseDownView`
* `mouseFollow`
* `mousePosition`
* `mousePressed`
* `mouseUp`
* `mouseWheel`
* `mouseWheelEnabled`
* `mouseWheelSpeed`
* `mouseView`
* `mouseX`
* `mouseY`
* `mouseZone`

### Keyboard
Only when the keyboard plugin is loaded, and the observables are only created after the key is pressed for the first time. Note that `*` is the key letter (capital) or digit number.

* `key_pressed_Key*`
* `key_pressed_Digit*`
* `key_pressed_ArrowLeft`
* `key_pressed_ArrowRight`
* `key_pressed_ArrowDown`
* `key_pressed_ArrowUp`

## Network and Arduino
After importing plugins/network and/or plugins/arduino the following observables become available.

### Network Remote
* `network_connected` - A boolean set by the environment to indicate connection status
* `network_address` - The host name or IP to connect to
* `network_port` - Port number
* `network_key` - Session key
* `network_connect` - When set to true it will attempt to connect to the specified address and port
* `network_error` - Set by the system when an error occurs

### Arduino Device
* `arduino_connected` - A boolean set to true when an arduino devices has been connected
* `arduino_d*` - Where * is 0-13. These are the digital pins, you can write booleans or numbers between 0-255, or read boolean values if that pin is set as an input
* `arduino_a*` - Where * is 0-5. These can be read with values between 0-1023 if these analog inputs are enabled
* `arduino_input_d*` - Set a digital pin to be an input
* `arduino_enabled_a*` - Enable an analog pin
* `arduino_tone` - Allow one digital pin to be a tone, set this to the pin number
* `arduino_servo_d9` - Make digital pin 9 a servo