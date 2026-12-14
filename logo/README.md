# bilibili-atpy logo assets

![artwork bilibili-atpy logo](preview.png)

| Set | Background | Use |
| --- | --- | --- |
| [artwork](artwork/) | Artwork | the supplied opaque plugin tile |

The files use the supplied approved artwork as their source.

AstrBot reads the root `logo.png` at its hard-coded path. That file is a 256 px compatibility copy. The `logo/` directory is the approved source for new exports and is excluded from plugin archive output.

## Files in each set

| File | Use |
| --- | --- |
| `bilibili-atpy-logo-1024.png` | Approved 1024 px raster master |
| `bilibili-atpy-logo-1024.webp` | Lossless WebP export of the master |
| `bilibili-atpy-logo-{32,64,128,256,512}.png` | Brand images for documentation and interfaces |
| `bilibili-atpy-icon-{16,32,48,64,128,192,256,512,1024}.png` | Application icons |
| `bilibili-atpy-favicon.ico` | Multi-resolution browser icon |
| `bilibili-atpy-apple-touch-icon-180.png` | Home screen icon for Apple devices |
| `bilibili-atpy-maskable-icon-512.png` | Padded icon for adaptive masks |

Use the 1024 px PNG as the source for new sizes. Check the result at its intended display size.
