<div align="center">

<img src="ssd1306-example.gif" alt="pico-ssd1306 demo animation" width="480">

# pico-ssd1306

**Simple SSD1306 OLED driver for the Raspberry Pi Pico and the pico-sdk — now able to erase again by drawing in black.**

[![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=white)](https://en.cppreference.com/w/c)
[![Raspberry Pi Pico](https://img.shields.io/badge/Raspberry_Pi_Pico-A22846?logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/products/raspberry-pi-pico/)
[![CMake](https://img.shields.io/badge/CMake-064F8C?logo=cmake&logoColor=white)](https://cmake.org)
[![License: MIT](https://img.shields.io/badge/License%3A%20MIT-green)](./LICENSE)

[About](#about) · [What's New](#-whats-new) · [Installation](#-installation) · [Quick Start](#-quick-start) · [Building the Example](#-building-the-example) · [Drawing Images](#-drawing-images) · [Custom Fonts](#-custom-fonts) · [License](#license)

</div>

---

## About

A fork of [daschr/pico-ssd1306](https://github.com/daschr/pico-ssd1306) — a lightweight C library for driving monochrome SSD1306 OLED displays (128x64 / 128x32 / 64x48, ...) over I2C from the [Raspberry Pi Pico C/C++ SDK](https://www.raspberrypi.com/documentation/microcontrollers/c_sdk.html).

The upstream project could only draw things **white** — you could clear the whole buffer or erase individual pixels and squares, but there was no way to erase lines, characters or strings without wiping the entire display. This fork adds the missing **black drawing (erase)** counterparts so you can cleanly remove text and lines from a running animation.

## ✨ What's New

Compared to the upstream library, the following functions were added:

| Function | Description |
|---|---|
| `ssd1306_clear_line()` | erase a line (Bresenham-style, same coordinates as `ssd1306_draw_line()`) |
| `ssd1306_clear_char_with_font()` | erase a character drawn with a custom font |
| `ssd1306_clear_char()` | erase a character drawn with the builtin 8x5 font |
| `ssd1306_clear_string_with_font()` | erase a string drawn with a custom font |
| `ssd1306_clear_string()` | erase a string drawn with the builtin 8x5 font |

> [!NOTE]
> `ssd1306_clear_pixel()` and `ssd1306_clear_square()` already existed upstream — the new functions bring the same "erase" capability to lines, characters and strings. Each `clear_*` variant is the exact counterpart of its `draw_*` sibling and takes the same parameters, so you can swap between drawing and erasing without changing anything else.

## 📦 Installation

Copy the three library files into your project:

- `font.h`
- `ssd1306.c`
- `ssd1306.h`

and add them to your `CMakeLists.txt` / build, then wire the display to an I2C instance (see the [example](example/example.c) for pin setup).

## 🚀 Quick Start

```c
#include "pico/stdlib.h"
#include "hardware/i2c.h"
#include "ssd1306.h"

int main(void) {
    i2c_init(i2c1, 400000);
    gpio_set_function(2, GPIO_FUNC_I2C);
    gpio_set_function(3, GPIO_FUNC_I2C);
    gpio_pull_up(2);
    gpio_pull_up(3);

    ssd1306_t disp;
    disp.external_vcc = false;
    ssd1306_init(&disp, 128, 64, 0x3C, i2c1);
    ssd1306_clear(&disp);

    ssd1306_draw_string(&disp, 8, 24, 2, "Hello!");
    ssd1306_show(&disp);
    sleep_ms(2000);

    ssd1306_clear_string(&disp, 8, 24, 2, "Hello!"); // erase it again
    ssd1306_show(&disp);
}
```

> [!TIP]
> Remember to call `ssd1306_show()` after every change — drawing functions only update the local buffer.

## 🔨 Building the Example

1. Set the `PICO_SDK_PATH` environment variable
2. Go to the `example/` directory
3. Build:

```bash
mkdir build && cd build && cmake .. && make
```

4. Copy the generated `ssd1306-example.uf2` onto your Pico (it appears as a mass-storage device in BOOTSEL mode)

## 🖼️ Drawing Images

The library can draw monochrome bitmaps using [`ssd1306_bmp_show_image`](https://daschr.github.io/pico-ssd1306/ssd1306_8h.html#a89d1f4edb34d5860df01a62512cc3949) and [`ssd1306_bmp_show_image_with_offset`](https://daschr.github.io/pico-ssd1306/ssd1306_8h.html#a1624a5ea20392d5614b84094e94160b0).

Convert an image to the supported format with [ImageMagick](https://imagemagick.org/):

```bash
convert your_image.png -monochrome your_image.bmp
```

Embed the image using a tool like `bin2c` (included in the *hxtools* package on Debian), or the version shipped in this repo:

```bash
cd tools/
make
./bin2c your_image.bmp your_image.h
```

A ready-made example can be found in the [example/](example/) directory.

## 🔤 Custom Fonts

You can use your own fonts when drawing with `ssd1306_draw_char_with_font` or `ssd1306_draw_string_with_font`. The font format is:

1. a 1-D `uint8_t` array with the following structure:
   1. the first element of the array is the **height**
   2. the second element of the array is the **width**
   3. the third element of the array is the **additional spacing between chars**
   4. the fourth element of the array is the **first ASCII character** this array stores
   5. the fifth element of the array is the **last ASCII character** this array stores
   6. the following elements encode the pixels of the characters vertically, line by line (see [custom fonts for microcontrollers](https://jared.geek.nz/2014/jan/custom-fonts-for-microcontrollers#drawing-fonts)); a line can be encoded as more than one `uint8_t` value when the *height* is greater than 8

Look at `font.h` and the fonts in the [example/](example/) directory for reference.

## 📚 Documentation

- Online Doxygen documentation: [daschr.github.io/pico-ssd1306](https://daschr.github.io/pico-ssd1306/)
- Or browse [`ssd1306.h`](ssd1306.h) — every function is documented inline

## License

Distributed under the [MIT](./LICENSE) license. Based on the work of David Schramm ([daschr/pico-ssd1306](https://github.com/daschr/pico-ssd1306)).
