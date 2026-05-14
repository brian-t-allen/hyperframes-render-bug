# Repro Composition

This folder is the Hyperframes project created by:

```bash
npx hyperframes init repro --non-interactive --example blank
```

The blank `index.html` has been replaced with a three-clip composition that demonstrates a video stretch after PNG transition overlays. No generator scripts are required.

Run:

```bash
npm run check
npm run render -- -o /tmp/hyperframes-stretch-repro.mp4 --fps 25 --quality draft --workers 2 --no-browser-gpu
```

Inspect `/tmp/hyperframes-stretch-repro.mp4` around:

- `31.600s - 33.600s`, where clip 02 starts at `32.600s`
- `63.360s - 65.360s`, where clip 03 starts at `64.360s`

The center 400x400 square in each source clip should stay square throughout the render.
