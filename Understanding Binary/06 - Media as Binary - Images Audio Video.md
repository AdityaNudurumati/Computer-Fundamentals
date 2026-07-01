# Media as Binary — Images, Pixels, RGB(A), Color Depth, Resolution, Audio, Video

> **Prerequisite:** [05 - Floating Point and Boolean](./05%20-%20Floating%20Point%20and%20Boolean.md). Big idea of this lesson: **all media is just huge arrays of numbers** — and numbers are just bits you already understand.

---

# 1. Definition

### What does "media as binary" mean?

A photo, a song, and a movie feel completely different from a number. But inside the computer, **each is stored as a large collection of numbers**, and each number is stored as bits — exactly the integers and floats from earlier lessons.

- **Image** = a grid of tiny colored dots (**pixels**), each dot = a few numbers describing its color.
- **Audio** = a long list of numbers describing air-pressure (sound wave height) sampled thousands of times per second.
- **Video** = many images (**frames**) shown rapidly in sequence, plus an audio track.

> **New words:**
> - **Pixel** ("picture element"): the smallest addressable dot of an image.
> - **Resolution:** how many pixels an image has (e.g., 1920×1080).
> - **Color depth (bit depth):** how many bits describe each pixel's color.
> - **Sample:** one measured number of a sound wave at one instant.

### Why does this exist / why store media as numbers?

Because bits are the *only* thing a computer can store. To let computers show photos, play music, and stream video, we must **digitize** the analog world (continuous light and sound) into discrete numbers. This process — turning smooth real-world signals into numbers — is called **digitization** or **sampling/quantization**.

---

# 2. Real-world Analogy

### The mosaic / graph-paper analogy for images

Imagine coloring on **graph paper**: each tiny square gets exactly one color. Step back and the squares blur into a smooth picture. That's a digital image — each square is a **pixel**, and the color of each square is written as numbers. More, smaller squares (higher **resolution**) → smoother picture.

### The "flip-book" analogy for video

A flip-book is a stack of slightly-different drawings; flipping fast creates the illusion of motion. Video is a flip-book of images (**frames**) shown ~24–60 times per second. Your eye fuses them into movement.

### The "measuring a wave with a ruler, many times a second" analogy for audio

Sound is a wave (air pressure rising and falling). To digitize it, the computer measures the wave's height thousands of times per second (like taking rapid ruler readings) and stores each reading as a number (**sample**). Play the numbers back through a speaker → the wave (sound) is recreated.

---

# 3. Internal Working

### How a pixel becomes bits (RGB)

The human eye has three types of color receptors: **Red, Green, Blue**. Any color we can see is a mix of these three. So displays make colors by mixing **R, G, B** light intensities. This is why images store color as three numbers: **RGB**.

```
One pixel (24-bit "true color"):
   Red   channel: 1 byte (0–255)  → how much red
   Green channel: 1 byte (0–255)  → how much green
   Blue  channel: 1 byte (0–255)  → how much blue
Total: 3 bytes = 24 bits per pixel
```
```
Color examples:
   (255,   0,   0) = pure red
   (  0, 255,   0) = pure green
   (  0,   0, 255) = pure blue
   (255, 255, 255) = white  (all full)
   (  0,   0,   0) = black  (all off)
   (255, 165,   0) = orange
```

> **❓ Why RGB (and not, say, red/yellow/blue like paint)?** Because *screens emit light* (additive color), and the eye's three cone types respond to roughly red, green, blue wavelengths. Mixing R+G+B light matches how our eyes perceive color, so three channels reproduce (almost) any visible color. Paint mixing (subtractive, CMY) is a different physical process used in printing.

### RGBA — the alpha channel

**RGBA** adds a 4th byte: **Alpha** = opacity/transparency (0 = fully transparent, 255 = fully opaque). Needed for overlapping images, PNG transparency, UI compositing.
```
One RGBA pixel = 4 bytes = 32 bits:  R  G  B  A
   (255, 0, 0, 128) = red at 50% transparency
```

### Color depth — how many bits per pixel

```
1-bit    : 2 colors (black/white)
8-bit    : 256 colors (old GIFs, palette-based)
24-bit   : 16,777,216 colors (2^24) — "true color", 8 bits per RGB channel
32-bit   : 24-bit color + 8-bit alpha (RGBA)
```
> **❓ Why 8 bits per channel (256 levels)?** The human eye can distinguish only a limited number of intensity steps per color — 256 levels per channel is enough that gradients look smooth to us, and 8 bits fits neatly in a byte. 8+8+8 = 24-bit "true color" gives ~16.7 million colors, beyond what most people can distinguish. (Pro/HDR workflows use 10–16 bits per channel for editing headroom.)

### How audio becomes bits (sampling + quantization)

Two knobs define audio quality:
```
Sample rate:  how many measurements per second (Hz)
   44,100 Hz (CD quality) — 44,100 samples every second
Bit depth:    how many bits per sample (precision of each measurement)
   16-bit — each sample is a value from -32,768 to +32,767
Channels:     1 (mono) or 2 (stereo)
```
> **❓ Why 44,100 Hz?** The **Nyquist theorem**: to capture a sound wave up to frequency F, you must sample at least **2×F**. Humans hear up to ~20,000 Hz, so ~44,100 Hz (a bit over 2×20kHz) captures the full audible range. Higher rates (48k, 96k) give headroom for editing.

### How video becomes bits

```
Video = sequence of frames (images) + audio track + timing.
   Frame rate: frames per second (fps) — 24 (film), 30, 60...
   Each frame: a full image (width × height × color depth).
```
Raw video is *enormous*, which is why **compression** (codecs) exists — next in the internal-working note.

### Why compression exists (the reason media files aren't gigantic)

**Raw** media is huge. A single 1920×1080 24-bit frame = 1920×1080×3 ≈ **6.2 MB**. At 30 fps that's ~186 MB **per second**. Unwatchable to store/stream raw.

**Compression** shrinks this by removing redundancy:
- **Lossless** (PNG, FLAC, ZIP): perfectly reconstructable; exploits repetition (e.g., "500 white pixels in a row" → store once + count).
- **Lossy** (JPEG, MP3, H.264): discards detail humans barely notice (subtle color/frequency changes); much smaller, not perfectly reconstructable.

> This is why a 6 MB raw frame becomes a ~200 KB JPEG — it throws away imperceptible detail.

---

# 4. Step-by-Step Explanation

### Step 1 — Build the smallest possible image (2×2)

A 2×2 RGB image = 4 pixels × 3 bytes = **12 bytes**:
```
Pixel layout:        Bytes (R G B per pixel):
 [red ][green]   →   FF 00 00 | 00 FF 00
 [blue][white]       00 00 FF | FF FF FF
```

### Step 2 — Compute an image's raw size

```
raw size (bytes) = width × height × (bits per pixel ÷ 8)

Full HD 1920×1080, 24-bit:
   1920 × 1080 × 3 = 6,220,800 bytes ≈ 6.2 MB (one uncompressed frame)
```

### Step 3 — Resolution vs quality

```
Resolution examples:
   640 × 480   (VGA)      = 307,200 pixels
   1920 × 1080 (Full HD)  = 2,073,600 pixels (~2 megapixels)
   3840 × 2160 (4K)       = 8,294,400 pixels (~8 MP)
```
More pixels = more detail = more bytes. This is the direct tradeoff.

### Step 4 — Digitize one instant of sound

A 16-bit sample of a wave at 60% of maximum positive amplitude:
```
0.60 × 32767 ≈ 19660  →  binary 0100 1100 1100 1100  →  stored as 2 bytes
```
Collect 44,100 of these per second per channel → that's the audio stream.

### Step 5 — Compute an audio file's raw size

```
raw size = sample_rate × bit_depth/8 × channels × seconds

1 second of CD audio: 44,100 × 2 × 2 = 176,400 bytes ≈ 172 KB/sec
A 3-minute song raw: ~31 MB (an MP3 compresses this to ~3 MB)
```

### Step 6 — Assemble video

```
1 second of raw 1080p30 video:
   6.2 MB/frame × 30 frames = ~186 MB/second   (before compression!)
```
Compression (H.264/H.265) reduces this by ~100–500×, enabling streaming.

---

# 5. Visual Diagrams

### Image = grid of pixels = array of bytes

```
   IMAGE (3×2 pixels, RGB)
   ┌──────┬──────┬──────┐
   │ P0   │ P1   │ P2   │      each Pi = (R,G,B) = 3 bytes
   ├──────┼──────┼──────┤
   │ P3   │ P4   │ P5   │
   └──────┴──────┴──────┘
            │
            ▼  laid out linearly in memory (row by row)
   [R0 G0 B0][R1 G1 B1][R2 G2 B2][R3 G3 B3][R4 G4 B4][R5 G5 B5]
   = 18 bytes total
```

### The digitization pipeline (analog → bits → analog)

```
  Real world (continuous)          Digital (discrete numbers)         Back to world
  ───────────────────────          ─────────────────────────         ─────────────
  Light  ──▶ Camera sensor ──▶ sample each pixel ──▶ R,G,B numbers ──▶ bits ──▶ file
  Sound  ──▶ Microphone    ──▶ sample the wave    ──▶ amplitude nums ──▶ bits ──▶ file
                                                                          │
                                                        bits ──▶ speaker/screen ──▶ senses
```

### Audio sampling (measuring the wave)

```
 amplitude
    ▲        •                       the dots (•) are SAMPLES —
    │      •   •         •           measured wave height at fixed
    │    •       •     •   •         time intervals (1/44100 s apart)
    │  •           • •       •       each dot stored as a 16-bit number
    └──┴──┴──┴──┴──┴──┴──┴──┴──▶ time
       more dots (higher sample rate) = more faithful reproduction
```

---

# 6. Examples

**RGB color codes (hex = the bytes you learned in lesson 02):**
```
#FF0000 = (255,0,0)   red        #808080 = (128,128,128) gray
#00FF00 = (0,255,0)   green       #FFA500 = (255,165,0)   orange
#0000FF = (0,0,255)   blue        #000000 = (0,0,0)       black
```
> A CSS color `#1E90FF` is literally **three bytes**: `0x1E 0x90 0xFF`. Web colors are just RGB bytes in hex — connecting directly to lesson 02.

**Memory example (a red pixel with alpha):**
```
(255, 0, 0, 255) RGBA → bytes FF 00 00 FF → opaque red
```

**Audio example:** silence = a long run of `0` samples; a loud moment = samples near ±32767.

---

# 7. Programming Connection

### Python (Pillow — read raw pixels)
```python
from PIL import Image
img = Image.new('RGB', (2, 2))
img.putpixel((0, 0), (255, 0, 0))   # top-left = red
print(img.getpixel((0, 0)))         # (255, 0, 0)
print(list(img.tobytes())[:6])      # [255,0,0, 0,0,0]  ← raw bytes!
```

### JavaScript (Canvas — pixels are a flat byte array)
```javascript
const ctx = canvas.getContext('2d');
const imgData = ctx.getImageData(0, 0, w, h);
// imgData.data is a Uint8ClampedArray: [R,G,B,A, R,G,B,A, ...]
imgData.data[0] = 255; // first pixel red
imgData.data[3] = 255; // first pixel fully opaque
```

### C (an image is just a byte buffer)
```c
unsigned char pixels[2*2*3];   // 2x2 RGB = 12 bytes
pixels[0] = 255; pixels[1] = 0; pixels[2] = 0;   // pixel 0 = red
// You index directly into raw memory — no abstraction.
```

### Dart (Flutter — color is a 32-bit ARGB integer)
```dart
const red = Color(0xFFFF0000);   // 0xAARRGGBB: A=FF, R=FF, G=00, B=00
print(red.red);    // 255
print(red.alpha);  // 255
```
> Notice Flutter packs A,R,G,B into a single 32-bit int — a direct use of byte-packing from lesson 02/03.

---

# 8. Memory Representation

A 2×2 RGB image in memory at `0x8000` (row-major order):
```
Address   Bytes     Pixel      Meaning
0x8000    FF 00 00  pixel(0,0) red
0x8003    00 FF 00  pixel(1,0) green
0x8006    00 00 FF  pixel(0,1) blue
0x8009    FF FF FF  pixel(1,1) white
```

One 16-bit stereo audio sample pair at `0x9000` (little-endian):
```
Address   Bytes    Meaning
0x9000    CC 4C    left  channel sample  (0x4CCC = 19660)
0x9002    CC 4C    right channel sample
```
> Everything here is just the **integers and byte-ordering** from lessons 02–04. Media isn't a new kind of data — it's arrays of the numbers you already understand.

---

# 9. Common Misconceptions

**❌ "Images are stored as pictures / some special visual format."**
✅ They're arrays of numbers (pixel color values). The "picture" only appears when those numbers drive a screen.

**❌ "RGB is like mixing paint (red+green = brown)."**
✅ Screens use **additive light** mixing: red + green light = **yellow**, and R+G+B = **white**. Paint is subtractive (different physics).

**❌ "More resolution always means better quality."**
✅ Resolution is pixel *count*; **color depth** (bits/pixel) and compression also hugely affect quality. A high-res but heavily-compressed image can look worse than a lower-res clean one.

**❌ "JPEG and PNG store pixels the same way."**
✅ PNG is **lossless**; JPEG is **lossy** (discards detail). Same displayed image, very different bytes and fidelity.

**❌ "Higher sample rate is the only thing that matters for audio."**
✅ Both **sample rate** (frequencies captured) and **bit depth** (dynamic range/precision) matter, plus channels and compression.

**❌ "Alpha is a color."**
✅ Alpha is **transparency**, not a color — it says how much the pixel blends with what's behind it.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a pixel? What does RGB stand for?
2. How many bytes does one 24-bit RGB pixel use? *(3)*
3. What does the alpha channel represent?

**Intermediate**
4. Why does 24-bit color give ~16.7 million colors? *(2²⁴)*
5. Compute the raw size of a 1920×1080 24-bit image. *(~6.2 MB)*
6. What is the difference between lossy and lossless compression?

**Advanced**
7. Why is CD audio sampled at 44,100 Hz? (Nyquist theorem.)
8. Why RGB specifically and not another set of primary colors?
9. Why do we need compression for video? Estimate raw 1080p30 bitrate. *(~186 MB/s)*
10. How is a color like `#FFA500` represented at the byte level, and how does that connect to hexadecimal?

---

# 11. Practice Questions

**Conceptual**
1. Explain how a smooth photo emerges from discrete pixels.
2. Why is raw video impractical to store, and what solves it?

**Numerical**
3. Raw size of a 640×480 RGBA image? *(640×480×4 = 1,228,800 bytes ≈ 1.2 MB)*
4. How many colors does 16-bit color depth allow? *(65,536)*

**Conversion**
5. Convert RGB (0,128,255) to a hex color code. *(#0080FF)*
6. What RGB triple is `#7F00FF`? *((127,0,255))*

**Output Prediction**
7. What color is RGB (255,255,0)? *(yellow)*
8. What does alpha = 0 do to a pixel? *(fully transparent/invisible)*

**Reasoning**
9. Two images are both 1000×1000 but one is 200 KB and one is 3 MB. Give two reasons why.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw a 3×3 grid; fill each cell with an RGB triple to make a simple pattern (e.g., a red cross on white).
2. Compute the raw byte size of a 100×100 24-bit image. *(30,000 bytes)*
3. Convert the color orange (255,165,0) to a hex code.
4. Compute how many bytes 5 seconds of mono 16-bit 44.1kHz audio takes. *(44100×2×5 = 441,000 bytes)*

---

# 13. Programming Exercises (Python)

**1 — Generate a gradient image (no library, raw bytes):**
```python
W, H = 256, 1
pixels = bytearray()
for x in range(W):
    pixels += bytes([x, 0, 255 - x])   # R rises, B falls → gradient
print(len(pixels))          # 768 = 256 * 3
print(list(pixels[:6]))     # [0,0,255, 1,0,254]
```

**2 — Hex color ↔ RGB:**
```python
def hex_to_rgb(h):
    h = h.lstrip('#')
    return tuple(int(h[i:i+2], 16) for i in (0, 2, 4))
def rgb_to_hex(r, g, b):
    return "#{:02X}{:02X}{:02X}".format(r, g, b)
print(hex_to_rgb("#FFA500"))       # (255, 165, 0)
print(rgb_to_hex(0, 128, 255))     # #0080FF
```

**3 — Compute raw media sizes:**
```python
def image_bytes(w, h, bits_per_pixel):
    return w * h * bits_per_pixel // 8
def audio_bytes(rate, bit_depth, channels, seconds):
    return rate * (bit_depth // 8) * channels * seconds
print(image_bytes(1920, 1080, 24))          # 6220800
print(audio_bytes(44100, 16, 2, 180))       # ~31 MB
```

---

# 14. Debugging Exercises

**1 — Forgetting the alpha byte (misaligned pixels):**
```python
# Reading an RGBA buffer as if it were RGB shifts every pixel!
data = [255,0,0,255, 0,255,0,255]   # 2 RGBA pixels
rgb_wrong = [data[i:i+3] for i in range(0, len(data), 3)]  # ❌ misaligned
rgb_right = [data[i:i+4] for i in range(0, len(data), 4)]  # ✅ step by 4
```

**2 — Channel order confusion (RGB vs BGR):**
Some libraries (OpenCV) store pixels as **BGR**, not RGB. Loading a BGR image and treating it as RGB swaps red and blue (skies turn orange). ✅ Fix: convert channel order explicitly.

**3 — Clamping overflow in color math:**
```python
brightness = 200 + 100      # 300 — but a channel maxes at 255!
value = min(255, brightness)  # ✅ clamp to 255 (else it wraps/overflows)
```
Connects to overflow from lesson 03: color channels are bytes and must be clamped.

---

# 15. Summary

- **All media = arrays of numbers = bits.** Images, audio, video are not special data types — they're the integers/floats you already know, arranged in bulk.
- **Image:** grid of **pixels**; each pixel = **RGB** (3 bytes) or **RGBA** (4 bytes). **Resolution** = pixel count; **color depth** = bits per pixel.
- **RGB** because screens emit light and eyes have R/G/B cones — additive mixing. **8 bits/channel** (256 levels) matches human perception → 24-bit "true color" ≈ 16.7M colors.
- **Audio** = wave sampled thousands of times/sec. **Sample rate** (44,100 Hz via Nyquist) + **bit depth** (16-bit) + channels define quality.
- **Video** = sequence of image frames + audio, at some **frame rate** (fps).
- Raw media is huge → **compression** (lossless like PNG/FLAC, lossy like JPEG/MP3/H.264) makes storage/streaming feasible.

---

# 16. Key Takeaways

1. **Media is just numbers in bulk** — hex colors are literally bytes (lesson 02), color math can overflow (lesson 03), and byte order matters (lesson 04).
2. **RGB(A) + color depth + resolution** fully describe a raw image; multiply them for file size.
3. **Digitization = sampling the analog world into discrete numbers**; more samples/bits = higher fidelity, bigger files.
4. **Compression is unavoidable** for real-world media, trading fidelity or CPU for size.

---

# 17. Next Topic Connection

You now know how *every kind of data* — numbers, text, decimals, images, sound, video — becomes bits. The final questions of this whole Binary journey are the **mechanical** ones:

- Where do these bits physically live, and how does the CPU **fetch** and **operate** on them?
- How do **bitwise operations** let programs manipulate individual bits directly?
- **How does the compiler decide data types**, and how does memory "know" a byte is an int vs a char?
- **How does Python know a variable is an integer**, and **how does C differ**?
- **How does the OS** sit between your program and the raw binary hardware?

Next: **[07 - Memory, the Machine & Languages](./07%20-%20Memory%20the%20Machine%20and%20Languages.md)** — the capstone that ties bits to the CPU, RAM, compilers, languages, and the operating system.

---

## Answers to Section 11
- **Q3:** 640×480×4 = 1,228,800 bytes (~1.2 MB).
- **Q4:** 65,536 colors.
- **Q5:** #0080FF.
- **Q6:** (127, 0, 255).
- **Q7:** yellow.
- **Q8:** fully transparent (invisible).
- **Q9:** Different compression (one lossy/heavily compressed, one lossless/raw) and/or different color depth or content complexity.
