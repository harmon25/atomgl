# AGENTS.md

## Project Overview

AtomGL is a C display driver library implementing a declarative display list approach for rendering. It supports multiple display models (ILI9341, SSD1306, Sharp Memory LCDs, etc.) and platforms (ESP32 microcontrollers, Linux with SDL for testing).

## Build & Run Commands

### ESP32 (Primary Platform)

```bash
# Clone and build for ESP32
cd /path/to/AtomVM/src/platforms/esp32/components/
git clone git@github.com:atomvm/atomgl.git

# Build with ESP-IDF
idf.py build
```

**Important**: AtomGL is an ESP32 component, not a standalone application.

### Linux (SDL Testing)

```bash
# Build SDL display driver
cd sdl_display
cmake -DLIBATOMVM_INCLUDE_PATH=/path-to/AtomVM/src/libAtomVM/
make
```

**Critical**: Must build SDL plugin with same options as AtomVM (e.g., AVM_DISABLE_SMP, AVM_DISABLE_TASK_DRIVER).

## Testing

### SDL Display Tests

```bash
cd sdl_display
# Run the test program
./display  # (compiled binary)
```

**Test Code**: `/home/harmon/Dev/harmon25-atomgl/sdl_display/test_display.erl`

**Note**: Test uses custom port communication format (not standard `$call` tuples) due to port.c limitations.

## Architecture Notes

### Display List Model

- **Declarative**: Each `update` call completely replaces the entire display list
- **Z-order**: Items rendered from tail to head (first item = topmost)
- **Memory Efficiency**: No frame buffer required - draws pixel-by-pixel on-the-fly
- **Best Practice**: Always include full-screen rectangle as last item for proper clearing

### Component Structure

- **Core Files**: `display_driver.c`, `display_common.c`, `display_items.c`
- **Display-Specific**: Separate drivers for each model (ili9341.c, ssd1306.c, etc.)
- **SDL Plugin**: `sdl_display/display.c` - built as shared library

## CI/CD

### GitHub Actions

- **ESP32 Builds**: `.github/workflows/esp32-build.yaml` - builds against multiple IDF versions
- **REUSE Compliance**: `.github/workflows/reuse-lint.yaml` - checks SPDX license compliance

### ESP32 Build Workflow

1. Checkout AtomVM repo (release-0.6)
2. Checkout AtomGL into components directory
3. Run `idf.py build` in ESP32 project directory
4. Run `idf.py size-components` for size analysis

## Key Quirks & Conventions

### Port Communication

- **Custom Format**: Uses `{self(), make_ref(), {update, Scene}}` instead of standard `{'$call', {self(), make_ref()}, {update, Scene}}`
- **Reason**: Tuple format change pending in port.c

### Memory Management

- **No Frame Buffer**: Drivers evaluate display content pixel-by-pixel
- **Small Footprint**: Designed for microcontrollers with limited RAM

### Display Options

- **SPI**: Most displays use SPI (configure spi_host first)
- **I²C**: Small OLEDs use I²C (configure i2c_host first)
- **Backlight**: Optional but recommended for visibility

## Required Dependencies

### ESP32 Build

- ESP-IDF toolchain
- AtomVM headers

### Linux Build

- zlib
- SDL (v1)
- AtomVM headers

## File Ownership

- **Main Component**: Root directory (C files for all display drivers)
- **SDL Plugin**: `sdl_display/` subdirectory
- **Documentation**: `docs/` directory
- **Tests**: `sdl_display/test_display.erl`

## Development Notes

- This is an ESP32 component, not a standalone app
- Linux build is for testing/development only
- Display drivers are platform-specific implementations
- The declarative model is key to understanding AtomGL
