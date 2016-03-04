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