# ESP32 Dasai GIF Server

Static file host for 84 short monochrome animations made for a **128 × 64 OLED** (SSD1306 class) on an ESP32. The ESP32
downloads one `.bin` file over HTTP and plays it frame by frame, so new animations can be added without reflashing
the board.

This repository holds the **files that are served**. The ESP32 player firmware is not in it.

## Contents

| Path | Purpose |
|---|---|
| `bins/000.bin` … `bins/083.bin` | 84 animations, 4010 frames in total, 15 to 117 frames each, about 4 MB |
| `index.html` | One-line page to check that the server is up |

## File format

A file is a plain sequence of frames, with no file header:

```text
frame = 1 byte   frame header
      + 1024 bytes image, 128 × 64 pixels, 1 bit per pixel
```

- Frame size is always 1025 bytes, so `frame count = file size / 1025`.
- Pixels are stored row by row, 16 bytes per row, most significant bit on the left; `1` is a lit pixel. This is the
  layout that `Adafruit_GFX::drawBitmap()` expects.
- The frame header is `10` in 3769 of the 4010 frames; the others hold 8, 16, 24, 32, 56 or 80. It looks like the
  frame delay in the units GIF uses (1/100 s), which would make the usual rate 10 frames per second. The converter is
  not in this repository, so treat that meaning as an assumption.

## Host the files

Any static web server works. For a local test:

```bash
git clone https://github.com/nguyenhuy0426/esp32_dasai_gif_server.git
cd esp32_dasai_gif_server
python3 -m http.server 8000
curl -s http://localhost:8000/bins/000.bin | wc -c     # 80975 bytes = 79 frames
```

From GitHub without a server of your own:

```text
https://raw.githubusercontent.com/nguyenhuy0426/esp32_dasai_gif_server/main/bins/000.bin
```

## Play a file on the ESP32

Minimal loop for the Arduino core with `HTTPClient` and `Adafruit_SSD1306`. It is an example written from the format
above and has not been tested on a board.

```cpp
static uint8_t frame[1025];

void playAnimation(const char *url) {
  HTTPClient http;
  http.begin(url);
  if (http.GET() == HTTP_CODE_OK) {
    WiFiClient *stream = http.getStreamPtr();
    int left = http.getSize();
    while (left >= (int)sizeof(frame) && stream->readBytes(frame, sizeof(frame)) == sizeof(frame)) {
      left -= sizeof(frame);
      display.clearDisplay();
      display.drawBitmap(0, 0, frame + 1, 128, 64, SSD1306_WHITE);
      display.display();
      delay(frame[0] * 10);
    }
  }
  http.end();
}
```

One frame fits in RAM, so a whole file never has to be buffered. For HTTPS addresses such as GitHub's, use
`WiFiClientSecure` with a root certificate.

## View a frame on a PC

```bash
python3 - <<'PY'
data = open("bins/000.bin", "rb").read()
image = data[1025 * 20 + 1 : 1025 * 21]          # frame 20
for y in range(0, 64, 2):
    print("".join("#" if image[y * 16 + x // 8] >> (7 - x % 8) & 1 else "." for x in range(128)))
PY
```

## Notes

- The animations are in the style of the Dasai Mochi desk toy. They are third-party artwork, kept here for a personal
  hobby build; the repository gives no license to reuse them.
- Never put Wi-Fi names or passwords in this repository. They belong in the firmware's own local configuration.

Author: Nguyen Nhat Huy
