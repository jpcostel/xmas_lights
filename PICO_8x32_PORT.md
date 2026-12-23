# Port xmas_lights to a single 8x32 WS2815 panel on a Pico 2 W

## Goal

On a new branch, add a standalone MicroPython build of this project that runs entirely on a
Raspberry Pi Pico 2 W driving one 8x32 WS2815 (12V) pixel panel. The Pico 2 W serves the same
web UI over Wi-Fi and runs the same four effects (twinkle, pulse, xmas, xmas_twinkle) plus off.
No Raspberry Pi, Flask, Blinka, sudo, subprocesses or watchdog script are involved.

Suggested branch name: `pico-8x32`.

## Scope rules

- Put all new code in a new `pico/` directory. Do not modify or delete the existing Pi files
  (`main.py`, `effects.py`, `wiring.py`, `webserver.py`, `watchdog.sh`, `templates/`, `push`).
  The current wall display keeps working from `main`.
- Target MicroPython v1.29.0 for `RPI_PICO2_W` (ARM build). No third-party packages: use only
  modules that ship with that firmware (`machine`, `rp2`, `framebuf`, `network`, `asyncio`,
  `math`, `random`, `time`, `json`, `os`).
- Wi-Fi credentials go in `pico/secrets.py`, which must be gitignored. Commit
  `pico/secrets_example.py` instead. Note that the repo's `push` script runs `git add *`;
  confirm `secrets.py` stays out of the commit.
- Write code that runs on the device, not CPython. Where CPython and MicroPython differ (see
  "MicroPython pitfalls"), follow MicroPython.

## Hardware (already built and wired, do not change)

| Item | Detail |
|---|---|
| Controller | Raspberry Pi Pico 2 W (RP2350) |
| Panel | 8 x 32 WS2815, 256 pixels, 12V, GRB byte order expected |
| Data | GP2 (physical pin 4) -> SN74AHCT125N buffer at 5V -> 330 ohm -> panel DIN |
| Panel BI (backup data) | Tied to GND |
| Power | 12V adapter -> fuse -> panel; MP1584 buck 12V -> 5V -> Schottky -> Pico VSYS |
| Current budget | Software cap `MAX_MA` in `config.py`, default 2000 mA |

The WS2815 timing used by the driver: 0 bit = 300 ns high / 1000 ns low, 1 bit = 700 ns high /
600 ns low, reset > 280 us. Do not switch to the built-in `neopixel` module: its default 0-bit
high time (400 ns) is outside the WS2815 spec (220 to 380 ns), and it disables interrupts for
the whole frame, which disrupts Wi-Fi.

## Files to create

```
pico/
  config.py            # panel settings (given below, verbatim)
  matrix.py            # PIO + DMA panel driver (given below, verbatim)
  calibrate.py         # orientation / color-order test (given below, verbatim)
  effects.py           # async ports of the four effects
  web.py               # minimal asyncio HTTP server + HTML page
  main.py              # boot: Wi-Fi, restore mode, run server + effect task
  secrets_example.py   # WIFI_SSID = "...", WIFI_PASSWORD = "...", HOSTNAME = "pixelpanel"
  README.md            # flashing, deploying, calibration, usage
```

Add `pico/secrets.py` and `pico/mode.txt` to `.gitignore`.

## Driver files (copy exactly)

These were written for this exact panel and wiring. Copy them verbatim; do not refactor.
`Matrix` subclasses `framebuf.FrameBuffer` in RGB565, so `fill`, `pixel`, `line`, `hline`,
`vline`, `rect`, `ellipse`, `text`, `scroll` and `blit` all work. Use `rgb(r, g, b)` to build
colors and `hue(h)` for a 0-255 color wheel. `show()` applies gamma (2.2), global brightness
and the current cap, then sends the frame by DMA. It returns the estimated panel current in mA.

### pico/config.py

```python
# Everything you might need to change lives here.
DATA_PIN = 2            # GP2 = physical pin 4
WIDTH, HEIGHT = 32, 8
COLOR_ORDER = "GRB"     # change to "RGB" if calibrate.py step 1 shows green

# How the LED chain snakes through the panel (calibrate.py tells you)
COLUMNS = True          # True: chain runs along the 8-pixel side
SERPENTINE = True       # True: every other line reverses
FLIP_X = False          # True: first LED is on the right
FLIP_Y = False          # True: first LED is on the bottom

BRIGHTNESS = 0.15       # 0.0 to 1.0
MAX_MA = 2000           # software cap on estimated panel current at 12V
IDLE_UA = 2100          # per-pixel draw even when black (WS2815B datasheet)
LIT_MA = 16             # extra per pixel at full output (conservative)
```

### pico/matrix.py

```python
"""8x32 12V pixel panel driver for Pico 2 W (MicroPython).

PIO generates the waveform and DMA feeds it, so interrupts stay enabled and
Wi-Fi is not stalled during a frame. Matrix is a framebuf.FrameBuffer, so
fill, pixel, line, rect, ellipse, text, scroll and blit all work on it.
"""
import array
import framebuf
import micropython
import time
import rp2
from machine import Pin
import config as cfg


# 10 MHz clock, 100 ns per cycle:
#   0 bit = 300 ns high, 1000 ns low     1 bit = 700 ns high, 600 ns low
@rp2.asm_pio(sideset_init=rp2.PIO.OUT_LOW, out_shiftdir=rp2.PIO.SHIFT_LEFT,
             autopull=True, pull_thresh=24, fifo_join=rp2.PIO.JOIN_TX)
def _ws2815():
    wrap_target()
    label("bit")
    out(x, 1)          .side(0) [5]
    jmp(not_x, "zero") .side(1) [2]
    jmp("bit")         .side(1) [3]
    label("zero")
    nop()              .side(0) [3]
    wrap()


def rgb(r, g, b):
    """0-255 components to the RGB565 value the drawing calls expect."""
    return ((r & 0xF8) << 8) | ((g & 0xFC) << 3) | (b >> 3)


def hue(h):
    """Colour wheel, h = 0-255."""
    h &= 255
    s, f = h // 43, (h % 43) * 6
    return rgb(*((255, f, 0), (255 - f, 255, 0), (0, 255, f),
                 (0, 255 - f, 255), (f, 0, 255), (255, 0, 255 - f))[s])


def build_map(w, h, columns, serpentine, flip_x, flip_y):
    """Table: (y * w + x) -> position in the LED chain."""
    m = array.array("H", [0] * (w * h))
    for y in range(h):
        for x in range(w):
            cx = w - 1 - x if flip_x else x
            cy = h - 1 - y if flip_y else y
            line, pos, n = (cx, cy, h) if columns else (cy, cx, w)
            if serpentine and line & 1:
                pos = n - 1 - pos
            m[y * w + x] = line * n + pos
    return m


class Matrix(framebuf.FrameBuffer):
    def __init__(self, sm_id=0):
        self.w, self.h = cfg.WIDTH, cfg.HEIGHT
        self.n = self.w * self.h
        self._fb = bytearray(self.n * 2)
        super().__init__(self._fb, self.w, self.h, framebuf.RGB565)
        self._tx = bytearray(self.n * 4)   # one 32-bit word per LED
        self._map = build_map(self.w, self.h, cfg.COLUMNS, cfg.SERPENTINE,
                              cfg.FLIP_X, cfg.FLIP_Y)
        self._off = tuple(3 - cfg.COLOR_ORDER.index(c) for c in "RGB")
        self.brightness(cfg.BRIGHTNESS)

        self._sm = rp2.StateMachine(sm_id, _ws2815, freq=10_000_000,
                                    sideset_base=Pin(cfg.DATA_PIN))
        self._sm.active(1)
        self._dma = rp2.DMA()
        self._ctrl = self._dma.pack_ctrl(
            size=2, inc_write=False, treq_sel=((sm_id >> 2) << 3) + (sm_id & 3))
        # 24 bits * 1.3 us per LED, plus the >280 us reset gap
        self._frame_us = self.n * 24 * 13 // 10 + 400
        self._t0 = time.ticks_add(time.ticks_us(), -self._frame_us)
        self.clear()

    def brightness(self, b):
        b = min(max(b, 0.0), 1.0) * 255
        self._l5 = bytes(int((i / 31) ** 2.2 * b + 0.5) for i in range(32))
        self._l6 = bytes(int((i / 63) ** 2.2 * b + 0.5) for i in range(64))

    @micropython.native
    def _pack(self):
        fb, tx, m, l5, l6 = self._fb, self._tx, self._map, self._l5, self._l6
        ro, go, bo = self._off
        total = 0
        for i in range(self.n):
            lo = fb[2 * i]
            hi = fb[2 * i + 1]
            r = l5[hi >> 3]
            g = l6[((hi & 7) << 3) | (lo >> 5)]
            b = l5[lo & 31]
            j = m[i] * 4
            tx[j + ro] = r
            tx[j + go] = g
            tx[j + bo] = b
            if g > r:
                r = g
            if b > r:
                r = b
            total += r
        return total

    @micropython.native
    def _scale(self, k):
        tx = self._tx
        for j in range(len(tx)):
            tx[j] = (tx[j] * k) >> 8

    def _wait(self):
        while self._dma.active():
            pass
        left = self._frame_us - time.ticks_diff(time.ticks_us(), self._t0)
        if 0 < left <= self._frame_us:
            time.sleep_us(left)

    def _send(self):
        self._t0 = time.ticks_us()
        self._dma.config(read=self._tx, write=self._sm, count=self.n,
                         ctrl=self._ctrl, trigger=True)

    def show(self):
        """Send the canvas. Returns the estimated panel current in mA."""
        self._wait()
        lit = self._pack() * cfg.LIT_MA // 255
        idle = self.n * cfg.IDLE_UA // 1000
        room = max(cfg.MAX_MA - idle, 0)
        if lit > room:
            self._scale(room * 256 // lit)
            lit = room
        self._send()
        return idle + lit

    def show_raw(self, pixels):
        """Calibration only: {chain_index: (r, g, b)}, no mapping or gamma."""
        self._wait()
        for j in range(len(self._tx)):
            self._tx[j] = 0
        for i, c in pixels.items():
            for off, v in zip(self._off, c):
                self._tx[i * 4 + off] = v
        self._send()

    def clear(self):
        self.fill(0)
        self.show()

    def scroll_text(self, s, color, ms=45):
        for x in range(self.w, -8 * len(s) - 1, -1):
            self.fill(0)
            self.text(s, x, 0, color)
            self.show()
            time.sleep_ms(ms)
```

### pico/calibrate.py

```python
"""Run this first. Follow the printed instructions, edit config.py, rerun."""
import time
from matrix import Matrix, rgb

m = Matrix()

print("1) First LED in the chain should be RED for 5 s.")
print("   Green instead? Set COLOR_ORDER = 'RGB'.")
m.show_raw({0: (40, 0, 0)})
time.sleep(5)

print("2) LEDs 0-7 light red one at a time, then 8-15 blue.")
print("   Starts on the right:         FLIP_X = True")
print("   Starts on the bottom:        FLIP_Y = True")
print("   Red runs along the LONG side: COLUMNS = False")
print("   Blue runs the same direction as red: SERPENTINE = False")
lit = {}
for i in range(16):
    lit[i] = (40, 0, 0) if i < 8 else (0, 0, 40)
    m.show_raw(lit)
    time.sleep_ms(400)
time.sleep(4)

print("3) Final check: 'F' reads normally at left. Corners:")
print("   top-left red, top-right green, bottom-left blue, bottom-right white")
m.fill(0)
m.text("F", 4, 0, rgb(255, 160, 0))
m.pixel(0, 0, rgb(255, 0, 0))
m.pixel(m.w - 1, 0, rgb(0, 255, 0))
m.pixel(0, m.h - 1, rgb(0, 0, 255))
m.pixel(m.w - 1, m.h - 1, rgb(255, 255, 255))
print("Estimated panel current:", m.show(), "mA")
```

## Porting the effects (`pico/effects.py`)

The Pi version addresses pixels as `strips[strand][index]` over 4 strands of 50. Replace that
with grid coordinates `(x, y)` on a `Matrix`, `x` in `0..31`, `y` in `0..7`, using `m.w` and
`m.h` rather than hard-coded numbers.

Each effect becomes an `async def effect_name(m)` that loops forever, draws a frame, calls
`m.show()`, then `await asyncio.sleep_ms(...)`. Every loop iteration must yield, so the web
server stays responsive and the task can be cancelled. Aim for about 30 to 50 fps (sleep 20 to
30 ms); 100 fps is not a goal.

Keep the visual behaviour of each effect:

1. **pulse** (`pulse_all`): whole panel breathes with `0.5 * (1 - cos(2*pi*t))` over a 4 s
   cycle; when brightness < 0.02 the hue advances by 0.08. Port `hsv_to_rgb` exactly.
2. **twinkle** and **xmas_twinkle** (`twinkle_stars`): background fill of Thanksgiving orange
   `(182, 86, 42)`; 150 stars at random `(x, y)` positions (allow duplicates, as the original
   does), each with random phase in `[0, 2*pi)` and speed in `[0.5, 2.0]`; star color is
   `(219, 186, 51)` scaled by `0.5 * (1 - cos(speed*t + phase))`. Both modes call this effect,
   as in the original `main.py`.
3. **xmas** (`blink` driven by the loop in the Pi `main.py`): for gaps `(2, 3, 5, 8)`, offsets
   `0..19`, 0.15 s per step. Pixel `i` is lit with `ci[i % 6]` when `(i + offset) % (gap + 1) == 0`,
   else off. Define `i` by walking the logical grid in a row-wise snake (row 0 left to right,
   row 1 right to left, and so on) so the chase flows continuously across the panel.
4. **off**: clear the panel and idle (no further frames).

Do not port `wiring.colorize`; it is broken (`i % 0`, undefined `gap`) and unused.

**Gamma:** `matrix.py` already applies gamma 2.2. Remove the manual `b = raw ** 2.2` from the
twinkle port, or brightness will be gamma-corrected twice and stars will look too dim and
abrupt.

**Colors:** `m.pixel` and `m.fill` take RGB565 values. Convert with `rgb(int(r), int(g), int(b))`
and clamp components to 0..255 before converting.

## Web UI and control (`pico/web.py`, `pico/main.py`)

- Serve on port 80 with `asyncio.start_server`. Handle only `GET /` and `GET /set/<mode>`;
  anything else returns 404. Valid modes: `twinkle`, `pulse`, `xmas`, `xmas_twinkle`, `off`.
  An unknown mode returns 400 and changes nothing (the Pi version raises `KeyError`).
- `/` returns the same page as `templates/index.html`: same buttons, same styling, current mode
  shown and its button highlighted. Render it with plain string formatting (no Jinja).
- `/set/<mode>` cancels the running effect task, clears the panel, starts the new effect task,
  writes the mode to `mode.txt` only if it changed (limit flash wear), then answers
  `303 See Other` with `Location: /`.
- Close each connection after responding (`Connection: close`). Read and ignore request headers
  up to the blank line before replying.
- `main.py`: create the `Matrix` once; set `network.hostname(HOSTNAME)` before activating the
  WLAN; connect in station mode with a timeout and print the IP address on the USB console;
  restore the mode from `mode.txt` (default `twinkle`) and start it immediately, before Wi-Fi
  finishes, so the panel lights even without a network; start the server once connected.
- If Wi-Fi drops, a background task retries every 30 s without stopping the effect. This replaces
  `watchdog.sh`.
- Wrap the top level in `try/finally` so a crash or Ctrl-C clears the panel.

## MicroPython pitfalls to respect

- `time.time()` returns whole seconds. Use `time.ticks_ms()` and `time.ticks_diff()` for all
  animation timing (`t = time.ticks_diff(now, t0) / 1000`).
- Check that every `random` function used exists on the device (`random.random`, `randrange`,
  `uniform`). If `uniform` is missing, use `a + (b - a) * random.random()`.
- No f-string format specs beyond the basics, no `dataclasses`, no `typing` at runtime.
- Keep per-frame allocation low: precompute star lists and the snake order once, outside the loop.
- `asyncio.CancelledError` must propagate out of effects; do not swallow it with a bare `except`.

## README (`pico/README.md`)

Cover, in this order:

1. **Flash firmware.** With the Pico in BOOTSEL mode, copy `RPI_PICO2_W-20260824-v1.29.0.uf2`
   (ARM, from micropython.org/download/RPI_PICO2_W) to the drive that appears.
2. **Deploy.** `pip install mpremote`, then from `pico/`:
   `mpremote cp config.py matrix.py calibrate.py effects.py web.py main.py secrets.py :`
3. **Calibrate.** With 12V connected, `mpremote run calibrate.py`, follow the printed prompts and
   edit `COLOR_ORDER`, `COLUMNS`, `SERPENTINE`, `FLIP_X`, `FLIP_Y` in `config.py`. Re-copy and
   rerun until the corner test is correct.
4. **Run.** Reset the board; the IP is printed on the console (`mpremote` to watch). Open
   `http://<HOSTNAME>.local/` or the IP from a phone on the same network.
5. **Current limit.** `MAX_MA = 2000` matches a 3A fuse. Raise it only with a larger fuse and a
   supply rated above the new limit.

## Acceptance checks

Run what can be run off-device, and state clearly what still needs hardware.

1. All files in `pico/` compile under CPython syntax checks (`python3 -m py_compile`).
2. With stub modules for `machine`, `rp2`, `framebuf`, `network`, `micropython` (stubs live in a
   test-only folder, not in `pico/`), each effect produces at least 10 frames without error, and
   the HTTP handler returns 200 for `/`, 303 for `/set/pulse`, 400 for `/set/bogus`, 404 for `/x`.
3. `config.py`, `matrix.py` and `calibrate.py` are byte-identical to the versions in this file.
4. No existing file outside `pico/` and `.gitignore` is modified.
5. Summary of changes in the final message, including anything you could not verify without the
   panel attached.
