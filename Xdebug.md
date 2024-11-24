Put the following into the apache2 php.ini file:

```
[xdebug]
extension=xdebug.so
zend_extension=xdebug.so
; Enable profiling trigger
xdebug.profiler_enable_trigger = 1
; Directory to save profiling files
xdebug.profiler_output_dir = /var/www/tmp
; Compress the profiling output to reduce file size
xdebug.profiler_output_compressed=1
; Optionally limit maximum function nesting level
xdebug.max_nesting_level=100
```