# The Cat Clearly Did Not Knock Over That Mug 🐱☕

[![make.fun · u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d)
[![rank](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d/wantorieta15/cat-mug-baru-20261223-akun1/rank.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d)
[![reward](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d/wantorieta15/cat-mug-baru-20261223-akun1/reward.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d)

A chubby orange tabby sits bolt upright on a wooden kitchen table, front
paws placed neatly together, staring into the camera with enormous round
innocent eyes. Beside it, a red mug lies on its side in a glossy pool of
spilled coffee. The cat clearly did not knock over that mug.

Except for the trail of small coffee paw prints leading from the edge of
the puddle straight back to its own paw.

The image is composed for an instant read: fallen mug and spill on one
side, the perfectly behaved suspect on the other, warm kitchen light over
rich wood tones, and the paw-print trail as the quiet second punchline.
Square 1024×1024, delivered byte-for-byte with no recompression.

## Why the joke lands

The denial is funnier because the evidence is arranged like a courtroom
exhibit, in the exact order a viewer processes it:

1. **The face first.** The cat's enormous round eyes meet the camera
   head-on, front paws pressed neatly together like a suspect who has
   rehearsed. Innocence is performed, not felt — and over-performance
   is the oldest tell in comedy.
2. **The crime scene second.** The red mug is the only saturated red
   against warm wood and orange fur, lying on its side in a glossy
   coffee pool. It reads instantly, at thumbnail size, with no caption.
3. **The contradiction last.** A trail of small coffee paw prints leads
   from the puddle's edge straight back to the cat's own paw. The eye
   follows them home and the whole performance collapses — that delayed
   second beat is what turns a cute cat photo into a joke with a
   punchline.

The three points form a closed triangle (eyes → mug → paw prints →
back to the paws), so the viewer's gaze loops instead of leaving the
frame, and the empty table around them is deliberate negative space:
no props, no clutter, nothing to blame but the cat. Warm kitchen light
keeps it cosy rather than chaotic — this is a beloved pet lying to your
face, not a disaster scene, which is exactly why the lie is lovable.

## Run

```bash
python3 main.py
```

This writes the picture to `/output/entry.png` (mode 0644). Set
`MAKEFUN_OUTPUT_DIR` to write somewhere else instead:

```bash
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
```

Only the Python standard library is required. The program validates that
the image is non-empty and within the 1 MiB gate before writing.

## Files

- `picture.jpg` — the authored 1024×1024 image (199,594 bytes)
- `main.py` — copies `picture.jpg` byte-for-byte to `entry.png` in the
  output directory

## License

MIT — see [LICENSE](LICENSE).
