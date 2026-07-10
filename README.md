# web to AVIF

Demo application showing how to use a custom build of [libav.js](https://github.com/Yahweasel/libav.js) to turn video
files into animated AVIFs in the browser.

## build

Installing the dependencies requires `make`, `cmake`, Emscripten, and `pkg-config` available in the environment.

```
pnpm i
```

Build the static site to `dist/`:

```
pnpm run build
```
