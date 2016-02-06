<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [window.phpdesktop](#windowphpdesktop)
  - [GetVersion()](#getversion)
  - [ToggleFullscreen()](#togglefullscreen)
  - [IsFullscreen()](#isfullscreen)
- [Other functions](#other-functions)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## window.phpdesktop

PHP Desktop Chrome exposes its API through the javascript "phpdesktop"
object that is binded to the "window" object. Below are the methods of this object:

### GetVersion()

Get the PHP Desktop version. This value is taken from the version info embedded in the phpdesktop executable.

### ToggleFullscreen()

To go into fullscreen mode or exit fullscreen mode.

### IsFullscreen()

Whether in fullscreen mode.


---


## Other functions

**window.close()**

> Close application window. See also [Issue #95](../issues/95).
