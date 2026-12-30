# FutabaSD08FA

Arduino library for Futaba SD08FA / NA202SD08FA VFD displays.

More from Somerled Design, including electronics kits, at [shop.somerled.design](https://shop.somerled.design).

## Features
- Text output via `Print`
- Cursor control (home, set cursor, blink)
- Brightness control
- Underline and blinking text
- Scrolling window helper

## Wiring
The library uses an 8-bit data bus plus a write strobe. Instantiate the
display with the write strobe pin first, followed by D0..D7 data pins.

```cpp
#include <FutabaSD08FA.h>

FutabaSD08FA vfd(2, 3, 4, 5, 6, 7, 8, 9, 10);

void setup() {
  vfd.begin(16, 2);
  vfd.print("Hello!");
}
```

## Examples
See the `examples/` folder for complete sketches.

## License
Public domain (Unlicense). See `LICENSE`.
