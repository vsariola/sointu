Requirements: sointu binaries, `wabt`

To generate streaming .wasm file:

```bash
sointu-compile -o . -arch=wasm -p song_sointu.yml
wat2wasm --enable-bulk-memory song_sointu.wat
```

To run the example:

```bash
npx serve .
```

`-p` makes the song stream: nothing is rendered when the module is instantiated; instead `r()` renders one row per call and returns the output pointer. The worker inlined in `webworker.html` calls it in a loop and sends finished audio to the page while rendering continues. Songs compiled without `-p` are not supported.
