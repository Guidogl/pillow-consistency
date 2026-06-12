# Pillow patterns — deep reference

Target: Pillow 10+ (the `pillow` package, imported as `PIL`). Read this when a SKILL.md
rule needs justification or an image comes out wrong.

## 1. Migration map: removed/legacy → modern

| Removed/legacy (do not write) | Modern replacement | Changed |
| --- | --- | --- |
| `Image.ANTIALIAS` | `Image.Resampling.LANCZOS` | removed 10.0 |
| `Image.BICUBIC` / `NEAREST` / `BILINEAR` bare | `Image.Resampling.BICUBIC` etc. | enum since 9.1 |
| `Image.FLIP_LEFT_RIGHT` bare | `Image.Transpose.FLIP_LEFT_RIGHT` | enum since 9.1 |
| `draw.textsize(text, font)` | `draw.textbbox((0, 0), text, font=font)` → derive w/h | removed 10.0 |
| `font.getsize(text)` | `font.getbbox(text)` / `draw.textlength(text, font=font)` | removed 10.0 |
| `im.tostring()` / `fromstring()` | `tobytes()` / `frombytes()` | ancient |
| `import Image` | `from PIL import Image` | PIL-era |
| `im.resize(size, Image.ANTIALIAS)` thumbnails | `im.thumbnail(size, Image.Resampling.LANCZOS)` | pattern |
| `ImageDraw.Draw(im).text(...)` with default font for real output | `ImageFont.truetype(path_or_name, px)` | practice |

Width/height from a bbox: `l, t, r, b = draw.textbbox((0, 0), text, font=font);
w, h = r - l, b - t` — note the bbox can have nonzero top (ascender space); anchor-aware
placement (`anchor="mm"`) is usually simpler than math.

## 2. Modes

| Mode | Meaning | Notes |
| --- | --- | --- |
| `RGB` | 3×8-bit | JPEG's mode |
| `RGBA` | + alpha | PNG/webp; JPEG-illegal |
| `L` | 8-bit gray | `convert("L")` uses luma weights |
| `LA` | gray + alpha | |
| `P` | 256-color palette | GIF; `convert("RGBA")` before pixel work |
| `1` | bilevel | dithers on convert by default |
| `I;16`, `I` | 16/32-bit int | scientific/medical sources |
| `F` | float | divide/scale before viewing |
| `CMYK`, `YCbCr` | print/JPEG internals | convert to RGB to process |

Rules:

- Inspect `im.mode` before assuming channels; branch or normalize early
  (`if im.mode != "RGB": im = im.convert("RGB")` for photo pipelines that drop alpha
  intentionally — composite onto a background first when alpha matters:

  ```python
  bg = Image.new("RGB", im.size, (255, 255, 255))
  bg.paste(im, mask=im.getchannel("A"))
  ```

- `convert("L")` ≠ desaturation-by-average; it's ITU-R 601 luma — correct, just know it.
- Palette images: most ops require conversion out of `P` first; converting back
  (`quantize()`) chooses the palette — `quantize(colors=64, dither=...)` for control.

## 3. Mode ↔ format compatibility

| Format | Accepts | Silent traps |
| --- | --- | --- |
| JPEG | RGB, L, CMYK | no alpha → raises on RGBA; quality re-encode loss; progressive flag |
| PNG | anything | large for photos; `optimize=True` helps |
| GIF | P (1-frame default) | quantizes; animation via `save_all`, `append_images`, `duration`, `loop` |
| WebP | RGB(A) | `lossless=True` option; good photo default when supported |
| TIFF | many, incl. 16-bit | multi-page via `save_all`/`seek` |
| BMP/ICO | basics | ICO wants explicit `sizes=` |

`save` keyword args worth knowing: `quality=85, optimize=True` (JPEG),
`exif=im.getexif().tobytes()` to *keep* metadata (saves drop it by default —
"my GPS data vanished" is a feature unless you re-attach), `dpi=(300, 300)` for print,
`icc_profile=im.info.get("icc_profile")` to preserve color profiles (dropping wide-gamut
profiles washes colors out).

## 4. Geometry

```python
im2 = im.resize((800, 600), Image.Resampling.LANCZOS)     # exact, returns new
im.thumbnail((800, 800), Image.Resampling.LANCZOS)        # in-place, aspect-keeping, shrink-only
cover = ImageOps.fit(im, (400, 400))                      # crop-to-aspect then resize
padded = ImageOps.pad(im, (400, 400), color="white")      # letterbox instead
contained = ImageOps.contain(im, (400, 400))              # resize within box, keep aspect

crop = im.crop((left, upper, right, lower))               # box convention
rot90 = im.transpose(Image.Transpose.ROTATE_90)           # lossless right angles
rot = im.rotate(7, expand=True, fillcolor="white", resample=Image.Resampling.BICUBIC)
```

- `rotate(angle)` is counter-clockwise and **crops to the original size** unless
  `expand=True` — clipped corners are the symptom.
- Resampling choice: LANCZOS photo downscale, BICUBIC general/upscale, NEAREST pixel
  art and label/mask images (anything else invents values).
- `thumbnail` never enlarges; for "fit, possibly enlarging" use `ImageOps.contain`.

## 5. Drawing and text

```python
from PIL import Image, ImageDraw, ImageFont

im = Image.new("RGBA", (640, 240), (255, 255, 255, 0))
draw = ImageDraw.Draw(im)
font = ImageFont.truetype("DejaVuSans.ttf", 36)

draw.rounded_rectangle((10, 10, 630, 230), radius=16, outline="black", width=3)
draw.text((320, 120), "Hello", font=font, fill="black", anchor="mm")  # centered
draw.line((0, 0, 640, 240), fill=(200, 0, 0, 128), width=2)
```

- `anchor=` ("la" default; "mm" = middle-middle) replaces manual centering math.
- Semi-transparent drawing needs an RGBA scratch layer composited over the base
  (drawing translucent fills directly onto RGB ignores alpha):

  ```python
  overlay = Image.new("RGBA", base.size, (0, 0, 0, 0))
  ImageDraw.Draw(overlay).rectangle(box, fill=(0, 0, 0, 96))
  out = Image.alpha_composite(base.convert("RGBA"), overlay)
  ```

- Watermark = the same pattern with text on the overlay.
- Font files: ship them or resolve explicitly; relying on system font paths breaks
  cross-platform. Pillow ≥10.1 `load_default(size=...)` exists, but truetype is the rule.

## 6. EXIF and metadata

```python
im = ImageOps.exif_transpose(im)        # bake orientation into pixels, clear the tag
exif = im.getexif()
dt = exif.get(0x9003)                   # DateTimeOriginal
im.save(out, exif=exif.tobytes())       # only if keeping metadata is intended
```

- Orientation handling belongs at *load*; doing it later double-rotates if some path
  already transposed.
- Privacy default: not passing `exif=` strips metadata — often desirable; make it a
  decision, not an accident.

## 7. numpy interop

```python
import numpy as np
arr = np.asarray(im)                    # (H, W, C) uint8, read-only view-ish
arr = arr.astype(np.float32) / 255.0
arr = np.clip(arr * 1.2, 0, 1)          # bulk math
im2 = Image.fromarray((arr * 255).astype(np.uint8))   # mode inferred: HxWx3→RGB, HxW→L
```

- `fromarray` of float arrays creates mode "F" — almost never what you want for saving;
  convert to uint8 first.
- Grayscale 16-bit: `np.asarray(im)` on `I;16` gives uint16 — keep dtype straight.
- Row order is top-to-bottom — matches screen coordinates, no flip needed (unlike some
  GL conventions).

## 8. Performance and batch hygiene

- `draft("RGB", (w, h))` before decoding large JPEGs for thumbnails — decodes at
  reduced scale, big speedup.
- `point(lut)` or numpy for per-pixel transforms; `ImageEnhance.Contrast(im).enhance(1.3)`
  family for tonal tweaks; `im.filter(ImageFilter.GaussianBlur(4))` for convolutions.
- Batch loops: open inside the loop's `with`, save, let the context close handles —
  thousand-file loops leak handles otherwise.
- `Image.open` verifies lazily: corrupt files can raise at `load()`/`save()` time —
  wrap per-file try/except in batch jobs and log failures rather than dying mid-batch.

## 9. Review checklist

1. `ANTIALIAS`/`textsize`/`getsize` — crashes on Pillow 10; migrate first.
2. RGBA/P → JPEG saves; missing background composite when flattening alpha.
3. No `exif_transpose` on photo inputs.
4. `resize` result discarded; `thumbnail` return value used.
5. Pixel loops with `getpixel`/`putpixel`; float arrays into `fromarray` unscaled.
6. Saves relying on wrong/odd extensions; metadata/ICC dropped or kept unintentionally.
7. `rotate` without `expand` clipping corners; NEAREST missing on mask scaling.
8. Default bitmap font in production imagery; missing-glyph boxes unhandled.
